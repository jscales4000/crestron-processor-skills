# Worked example: projector polling class

## Request

Please review this SIMPL# Pro class before I load it. Target is a CP3 running in the room now, moving to a CP4 next quarter. It polls a projector over TCP.

```csharp
using System;
using System.Threading;
using Crestron.SimplSharp;
using Crestron.SimplSharp.CrestronSockets;
using Crestron.SimplSharpPro;

public class ControlSystem : CrestronControlSystem
{
    private TCPClient _client;
    private Thread _poll;
    private bool _power;

    public ControlSystem() : base()
    {
        _client = new TCPClient("192.0.2.10", 4352, 1024);
        _client.ConnectToServer();
        _poll = new Thread(PollLoop);
        _poll.Start();
    }

    public override void InitializeSystem()
    {
    }

    private void PollLoop()
    {
        while (true)
        {
            var cmd = System.Text.Encoding.ASCII.GetBytes("%1POWR ?\r");
            _client.SendData(cmd, cmd.Length);
            int n = _client.ReceiveData();
            string reply = System.Text.Encoding.ASCII.GetString(_client.IncomingDataBuffer, 0, n);
            _power = reply.Contains("=1");
            Console.WriteLine("power " + _power);
            Thread.Sleep(500);
        }
    }
}
```

## Reply with the skill

### 1. Status

Not ready to load: 0 blocking, 8 risks, 1 to confirm on target

### 2. Target

| Item | Value |
|---|---|
| Series now | CP3 (3-Series) |
| Series planned | CP4 (4-Series), next quarter |
| Program type | SIMPL# Pro program |
| Firmware | Not recorded |
| SDK or tool version | Not recorded |
| Device protocol | Not stated |

Questions:

- What firmware version is on the CP3 now, and what will the CP4 run?
- Which SDK or tool version builds this program now, and which will build it for the CP4?
- What protocol does the projector speak, and do you have the manufacturer's protocol document? I have not inferred the protocol from the command string or the port.

The code contains a hard-coded IP address. I refer to it below as `<address>`.

### 3. Findings

| # | Construct | What it will do | Class | Basis |
|---|---|---|---|---|
| 1 | Start-up: constructor calls `ConnectToServer()` and starts the poll thread; `InitializeSystem` is empty | All device start-up runs inside the constructor. If the connect waits or throws when the projector is absent, program start waits or fails with it. | Risk | Code shown |
| 2 | Threads and timers: `while (true)` in `PollLoop`, on a `System.Threading.Thread` | The loop has no exit condition and nothing in the class ends it at program stop. | Risk | Code shown. `CrestronThread` and `CTimer` are Documented for this. |
| 3 | Blocking calls: `_client.ConnectToServer()` and `_client.ReceiveData()` with no timeout in the code | If the projector does not answer, the code has no way out of these calls. Polling stops at that point, and in the constructor so does start-up. | Risk | Code shown. How long each call waits is Needs test. |
| 4 | Connection state: result of `ConnectToServer()` discarded; no check before `SendData`; no reconnect | A failed connect is not noticed. A connection lost later is not noticed or retried. The loop keeps sending to a dead client. | Risk | Code shown |
| 5 | Exceptions: no `try`/`catch` in `PollLoop` or the constructor | Any exception in the loop (for example from `GetString` when `n` is not a valid length, or from a socket call) ends the thread. Polling stops and nothing reports it. | Risk | Code shown |
| 6 | Logging: `Console.WriteLine("power " + _power)` is the only output | Faults do not reach the error log. Connect failures, send failures and a dead poll thread leave no record. | Risk | Code shown. `ErrorLog` is Documented for this. |
| 7 | Data handling: one `ReceiveData()` treated as one whole reply; `reply.Contains("=1")` | A reply split across two reads, or two replies in one read, is misread. A slow reply sets `_power` to false although the projector is on. `n` is used as a length without a check. | Risk | Code shown |
| 8 | Fixed values: `<address>`, port `4352` and buffer size `1024` hard-coded in the constructor | A changed projector address or port needs a rebuild and reload. | Risk | Code shown |
| 9 | .NET types from outside Crestron namespaces: `System.Threading.Thread` (including `Thread.Sleep`), `System.Text.Encoding`, `System.Console` | Whether each of these builds and is permitted on the CP3 as a SIMPL# Pro program, and on the CP4, is not known from the code. | Confirm on target | Needs test |

Changes:

- Finding 1: move the connect and the start of polling out of the constructor into `InitializeSystem` or later, so the constructor does no work that can block or throw.
- Finding 2: give the loop a stop flag it tests on every pass, set that flag when the program stops, and run the loop on `CrestronThread` or replace it with a `CTimer` (both Documented).
- Finding 3: put a bound on how long connect and receive can wait, so a silent projector cannot hold the thread forever.
- Finding 4: check the result of `ConnectToServer()`, check the connection before each send, and retry the connect after a delay when it is lost.
- Finding 5: catch exceptions inside the loop body, log them, and continue to the next pass instead of letting the thread end.
- Finding 6: write connect failures, send and receive failures and caught exceptions to `ErrorLog` (Documented) instead of the console.
- Finding 7: check `n` before use, collect received bytes until the reply terminator from the protocol document arrives, and parse only whole replies.
- Finding 8: take the address and port from configuration instead of constants in the constructor.
- Finding 9: build for the CP3 and for the CP4 with the SDK or tool version each will use, and record which of these types each build accepts.

### 4. Not shown

- **Program stop handling.** No stop handler is shown. It would need to end the poll loop and disconnect the client.
- **Readers of `_power`.** The field is written on the poll thread and not read anywhere in the code shown. If another thread or a callback reads it, the code that reads it would need to show how the two are kept consistent.
- **What uses the power state.** No touch panel, signal or other output is shown. It would need to show what happens when the state is unknown or stale.
- **Device registration and the rest of `InitializeSystem`.** It is empty here. Any panels or devices the room uses would need to be registered there or later.
- **The projector's protocol document.** It would need to give the reply format, the terminator, the reply timing and the minimum poll interval, to judge the command string and the 500 ms interval.
- **Configuration source.** Nothing shows where an address or port would come from other than the constants.

### 5. Test plan

Observe each of these on the CP3 before the room depends on the code, and again on the CP4 after the move.

1. Build with the SDK or tool version recorded for the target. Record whether the build accepts `System.Threading.Thread`, `System.Text.Encoding` and `System.Console`.
2. Start the program with the projector connected and on. Confirm the program reaches its running state and the power state reads true.
3. Start the program with the projector disconnected. Record how long program start takes and what appears in the error log.
4. With polling running, unplug the projector's network cable. Record whether polling continues, whether the error log shows the fault, and what the power state reads.
5. Plug the cable back in. Record whether polling resumes without a program restart.
6. Turn the projector off and on at the device. Confirm the power state follows in both directions and record the delay.
7. Stop the program and restart it several times. After each stop, confirm the poll thread has ended and the connection to the projector is closed.
8. Leave the program polling for several hours. Check the error log and confirm the power state still follows the projector.

Limits: nothing was compiled or run. Series, firmware and SDK differences need a build and a test on the target. Device behaviour needs the projector's protocol document. This review covers only the code shown.

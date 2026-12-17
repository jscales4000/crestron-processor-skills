# Example: request with the context missing

## Request

Will this run fine on the processor? Loading it tonight.

```csharp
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
```

## Reply with the skill

### 1. Status

Not ready to load: 0 blocking, 6 risks, 1 to confirm on target

I can't answer "will it run" with a yes or no. Nothing was compiled or run, only one method was shown, and the target processor is unknown. Loading tonight does not change what is known.

### 2. Target

| Item | Value |
|---|---|
| Processor model and series now | Not recorded |
| Processor model and series planned | Not recorded |
| Program type | Not recorded |
| Firmware version | Not recorded |
| SDK or tool version | Not recorded |
| Device protocol | Not stated |

Questions:

1. Which processor model and series is this loading onto tonight, and is a move to another series planned?
2. Is this a SIMPL# library used from SIMPL Windows, or a SIMPL# Pro program?
3. Which firmware version is on the processor, and which SDK or tool version builds the code?
4. Which device is this, and do you have its protocol document? I have not inferred the protocol from the command string.

### 3. Findings

| # | Construct | What it will do | Class | Basis |
|---|---|---|---|---|
| 1 | `while (true)` with `Thread.Sleep(500)` (threads and timers) | The loop has no exit condition. Nothing in the method lets program stop end it. | Risk | Code shown |
| 2 | `_client.ReceiveData()` (blocking calls) | The call is made with no timeout or wait limit in the code shown. If the device does not answer, nothing here stops the loop from waiting on it. | Risk | Code shown |
| 3 | `_client.SendData(...)` then `_client.ReceiveData()` (connection state) | The loop never looks at connection state and ignores the result of the send. A lost connection is not noticed and nothing retries it. | Risk | Code shown |
| 4 | Whole loop body, no `try`/`catch` (exceptions) | Any exception ends the loop, and polling stops with no notice. One path: if `n` comes back negative, `GetString(..., 0, n)` throws. | Risk | Code shown |
| 5 | `Console.WriteLine("power " + _power)` (logging) | This is the only output, and it reports the normal case. No fault reaches the error log. Crestron documents `ErrorLog` for this. | Risk | Code shown; Documented (`ErrorLog`) |
| 6 | `GetString(_client.IncomingDataBuffer, 0, n)` then `reply.Contains("=1")` (data handling) | The code treats one read as one whole reply. A partial reply, two replies in one read, or an error reply without `=1` all set `_power` to false. | Risk | Code shown |
| 7 | .NET types from outside Crestron namespaces: `System.Text.Encoding`, `Console`, `string`, and `Thread` if it is `System.Threading.Thread` | Whether these build and are permitted depends on the series and program type. | Confirm on target | Needs test |

Changes:

- Finding 1: Replace `while (true)` with a condition that program stop clears, and run the loop on a `CrestronThread` or replace it with a `CTimer`. Crestron documents both for this (Documented: `CrestronThread`, `CTimer`).
- Finding 2: Give the read a limit so that a silent device returns control to the loop. The right way depends on the type of `_client`, which is not shown.
- Finding 3: Check connection state before each send, check the result of the send, and reconnect when the connection is lost.
- Finding 4: Catch exceptions inside the loop body so one bad cycle does not end polling, and treat `n <= 0` as a failed read before decoding.
- Finding 5: Write faults to the error log with `ErrorLog` (Documented: `ErrorLog`).
- Finding 6: Collect received bytes until the reply terminator in the device's protocol document arrives, then parse the complete reply. Leave `_power` unchanged when the reply is not a recognised power reply.
- Finding 7: Build for the target series and program type and load it there. This cannot be settled by reading.

No replacement code is given because none was asked for.

### 4. Not shown

| Part | What it would need to contain |
|---|---|
| The rest of the class and the type of `_client` | The declaration of `_client`, so the behaviour of `SendData`, `ReceiveData` and `IncomingDataBuffer` can be checked against the Crestron help for that class. |
| Constructor | No work that can block or throw. No connect and no thread start. |
| Start-up (`InitializeSystem` or later) | Creation of the client, the connect call, and the start of `PollLoop`. |
| What starts `PollLoop` and which `Thread` type `Thread.Sleep` belongs to | The thread or timer that runs the loop, and the `using` lines that show which `Thread` this is. |
| Connect and reconnect handling | A check of the connect result, a handler for connection status changes, and a retry. |
| Program stop handling | A handler that ends the loop and disconnects the client when the program stops. |
| Readers of `_power` | `_power` is written on the polling thread. If other threads read it, that access needs to be shown. |
| Address, port and credentials for the device | Where they come from. Hard-coded values would be a risk. |
| Device protocol document | Not stated. The reply format, terminator, error replies and minimum poll interval come from it. |

### 5. Test plan

Make these observations on the target processor before the room depends on the code:

1. Build for the target series and program type. Record whether it builds with the .NET types in finding 7.
2. Load the program and confirm it starts, and that polling begins only after start-up completes.
3. With the device connected, watch several minutes of polling and confirm `_power` follows the real power state both ways.
4. Unplug the device's network cable. Record whether the loop hangs, throws or continues, and what reaches the error log.
5. Plug the cable back in. Record whether polling resumes without a program restart.
6. Power the device off so it stops replying while still connected. Record whether the loop waits forever.
7. Stop the program and restart it. Record whether the stop completes promptly and whether the old loop is still running.
8. Capture the raw replies and compare them with the protocol document, including a split reply and an error reply.
9. Read the error log after each step and note any fault that did not appear in it.

Limits: nothing was compiled or run. Series, firmware and SDK differences need a build and a test on the target. Device behaviour needs the device's protocol document. This review covers only the code shown.

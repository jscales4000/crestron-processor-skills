# SIMPL# code review worksheet

Use this on processor-side C# before it is loaded. It works on paper, with no account.

The decision it supports: **is this ready to load, and what must I watch it do on the processor before the room depends on it?**

## 1. Target

| | |
|---|---|
| Processor model and series now | |
| Series it will move to, if any | |
| Program type (SIMPL# library / SIMPL# Pro) | |
| Firmware and SDK version | |
| Device protocol document read? | |

If the series is blank, anything that depends on it cannot be answered.

## 2. Review questions

Mark each `OK`, `Finding` or `Not shown`.

| Area | Question | Result |
|---|---|---|
| Start-up | Does the constructor avoid work that can block or throw? | |
| Start-up | Does device start-up happen in `InitializeSystem` or later? | |
| Threads | Does every loop have an exit condition? | |
| Threads | Does program stop end every thread and timer? | |
| Blocking | Can any call wait forever on a silent device? | |
| Connection | Is the result of connect checked? | |
| Connection | Is a lost connection noticed and retried? | |
| Exceptions | Is there a handler inside every thread body and callback? | |
| Logging | Do faults reach the processor error log? | |
| Data | Does the code cope with a split or merged reply? | |
| Shared state | Is any field written on one thread and read on another? | |
| Fixed values | Are addresses, ports or credentials in the source? | |

## 3. Classify each finding

| Class | Meaning |
|---|---|
| Blocking | Fails in normal operation on any target |
| Risk | Works until an ordinary event: device unplugged, slow reply, program stop |
| Confirm on target | Depends on series, firmware or SDK. Build and test to know. |

## 4. Test on the processor

- [ ] Start with the device powered off. Does the program finish starting?
- [ ] Unplug the device for a minute. Is it logged? Does polling resume unaided?
- [ ] Stop the program. Does it stop promptly, with no thread left running?
- [ ] Leave it for a day. Is the error log quiet and the state still correct?

## Annotated example

Fictional code. The address is from a documentation-only range.

### Before

```csharp
public ControlSystem() : base()
{
    _client = new TCPClient("192.0.2.10", 4352, 1024);   // [1] fixed address in source
    _client.ConnectToServer();                           // [2] blocks in the constructor; result ignored
    _poll = new Thread(PollLoop);                        // [3] System.Threading: confirm on target
    _poll.Start();
}

private void PollLoop()
{
    while (true)                                         // [4] no exit; program stop cannot end it
    {
        var cmd = System.Text.Encoding.ASCII.GetBytes("%1POWR ?\r");
        _client.SendData(cmd, cmd.Length);               // [5] sends whether connected or not
        int n = _client.ReceiveData();                   // [6] waits forever if the device is silent
        string reply = System.Text.Encoding.ASCII.GetString(_client.IncomingDataBuffer, 0, n);
        _power = reply.Contains("=1");                   // [7] assumes one read is one whole reply
        Console.WriteLine("power " + _power);            // [8] not the error log: confirm on target
        Thread.Sleep(500);                               // [9] no handler: one exception ends polling silently
    }
}
```

| # | Class | What it will do |
|---|---|---|
| 2 | Risk | With the device off at boot, start-up waits on the connect. Nothing checks whether it succeeded. |
| 4 | Risk | The loop outlives a program stop request. |
| 5, 6 | Risk | After a dropped connection the loop keeps sending, and a silent device stalls it with no log entry. |
| 7 | Risk | A reply split across two reads, or two replies in one, sets the wrong state. |
| 9 | Risk | Any exception ends the thread. The room keeps showing the last value. |
| 3, 8 | Confirm on target | Whether these build and behave as intended depends on the series and program type. |
| 1 | Risk | A changed device address needs a rebuild. |

### After (shape of the change)

`// Not compiled. Not tested on a processor.`

- The constructor only registers for the program status event. Connecting and starting the poll move to `InitializeSystem`.
- The loop runs while a `_running` flag is true. The program-stopping event clears the flag and disconnects the client.
- Each pass checks the client's connection status first. If not connected, it tries to connect and logs the result with `ErrorLog`.
- The body of the loop sits inside a `try`/`catch` that logs the exception and carries on.
- Received bytes are appended to a buffer and split on the reply terminator before any parsing.
- The address and port come from configuration.
- The thread and timer classes are the Crestron ones (`CrestronThread`, `CTimer`), so one source serves both series. Confirm by building for each target.

The worksheet does not supply finished code. The member names for each of these changes are in the Crestron SIMPL# help. Build against your SDK, then run the four tests in section 4.

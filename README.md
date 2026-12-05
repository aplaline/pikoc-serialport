# pikoc-serialport

Serial ports for [Pikoc](https://github.com/aplaline/pikoc): open a port, set its speed and framing, read and write bytes, and list the ports a machine has.

It's the native piece behind Pikoc Desktop's serial feature. It doesn't depend on Pikoc Desktop and works in any Pikoc program.

Status: **Linux, macOS and Windows**, with the same API on each. Off those (WASI), a program still builds, but finds no ports and can't open one.

## Use

```pikoc
import { listPorts, openPort, Parity } from "padcom/serialport"

for (const p of await listPorts()) {
  println(`${p.path} ${p.vendorId ?? ""}:${p.productId ?? ""} ${p.product ?? ""}`)
}

const port = openPort("/dev/ttyUSB0", { baudRate: 115200 })   // 8N1, no flow control ("/dev/cu.usbmodem1101", "COM5")
await port.write(new TextEncoder().encode("AT\r"))
for await (const chunk of port) {
  // chunk: Uint8Array
}
port.close()
```

- `openPort(path, options)` opens the port exclusively, so a second open fails with `BUSY`. It also sets raw mode, so no line editing, echo or translation happens. The path is what `listPorts()` gives:
  - Linux: `/dev/ttyUSB0`, `/dev/ttyACM0`, `/dev/ttyS0`;
  - macOS: `/dev/cu.usbserial-…`, `/dev/cu.usbmodem…` (the callout device; a `/dev/tty.*` one waits for carrier);
  - Windows: `COM5` (`\\.\COM5` works too, and is how COM10 and up open).

  Options:
  - `baudRate`: one of the standard rates from 1200 to 4000000 (`STANDARD_RATES`), the same on every system;
  - `dataBits`: 5 to 8, default 8;
  - `parity`: `None` (the default), `Even` or `Odd`;
  - `stopBits`: 1 (the default) or 2;
  - `flowControl`: `None` (the default) or `Hardware`, which is RTS/CTS.
- `SerialPort` implements `ByteStream`:
  - `read()` resolves with the bytes that arrived, or `null` at the end;
  - `write(bytes)`;
  - `close()`;
  - `flush()`, which drops pending input and output;
  - `for await` over the chunks.

  `ByteStream` is the transport-neutral interface for protocol libraries (Modbus, GRBL, …): they take any byte stream, not only a serial port. It is the standard library's (`std/streams`, pikoc 0.10.0), re-exported here, so a serial port, `std/net`'s `TcpStream` and `UdpStream`, `std/fs`' `FileStream` and `bytePipe()` all fit the same code.
- `listPorts()` lists the serial ports. A port on a USB device also carries its vendor and product IDs (four lowercase hex digits), serial number, manufacturer and product name, where the system knows them:
  - Linux: the ttys that have a device behind them, except 8250 placeholders (sysfs `type` 0), in name order;
  - macOS: every serial device IOKit has (`IOSerialBSDClient`), by its callout device, in name order;
  - Windows: every present device of the Ports class with a `COMn` name, COM2 before COM10. The serial number comes from the device instance ID (or its parent's, for one interface of a composite device), the product name from what the device reports on USB, and the manufacturer from its driver, except Windows' own class driver (usbser.sys says "Microsoft").
- Errors are `SerialError` with a `code`:
  - `NOT_FOUND`;
  - `PERMISSION_DENIED`: on Linux, add the user to the `dialout` group;
  - `BUSY`: another program has it open (on Windows, also a port the user may not open);
  - `NOT_A_SERIAL_PORT`;
  - `UNSUPPORTED`: an option the port can't do;
  - `CLOSED`;
  - `IO`.

  It also carries the `errno` (on Windows, the Windows error code), and a message that says what was being done.

## Example

`examples/monitor.pi` is a small serial monitor:
- with no arguments, it lists the ports;
- with a path and a baud rate, it sends what you type and prints what arrives.

```sh
pikoc run examples/monitor.pi
pikoc run examples/monitor.pi -- /dev/ttyUSB0 115200
pikoc run examples/monitor.pi -- COM5 115200
```

## Known limits

- It needs pikoc 0.15.0 or later (`std/posix`, `std/streams`' `ByteStream`, `DataView`). Linux lists ports through [pikoc-linux-sysfs](https://github.com/aplaline/pikoc-linux-sysfs).
- Closing a port ends a `read()` that is already waiting: it settles with `null`.
- How a port is read differs:
  - Linux reads through the runtime's I/O threads, which wait for data.
  - macOS and Windows try a read on the event loop and, while nothing has arrived, try again after a short wait (1 ms, growing to 10 ms while the port is quiet). macOS's `poll()` doesn't support devices, so a waiting read couldn't be ended by `close()`. On Windows, a synchronous read would hold back every write on the same handle, so the port is opened for overlapped I/O. A quiet port costs a timer tick every 10 ms, and the first bytes after a quiet spell arrive up to 10 ms late.
- macOS lists ports through IOKit, loaded with `dlopen` (as pikoc's runtime loads Security.framework), so a program needs no macOS SDK frameworks to build. A pseudo-terminal there ignores exclusive mode, so the `BUSY` test runs on Linux only (a real port does refuse a second open).
- Off Linux, macOS and Windows (wasm32-wasi), `listPorts()` is empty and `openPort` fails with `UNSUPPORTED`. It doesn't build for wasm32-browser, which has no `std/process`.

## Tests

Each system runs its own (`pikoc test .` would also run the other systems'; CI lists them in `.github/workflows/ci.yml`):

```sh
pikoc test unsupported.test.pi win32.test.pi serialport.test.pi list.test.pi        # Linux
pikoc test unsupported.test.pi win32.test.pi serialport.test.pi list.macos.test.pi  # macOS
pikoc test unsupported.test.pi win32.test.pi serialport.windows.test.pi             # Windows
```

The tests need no hardware:
- on Linux and macOS, a pseudo-terminal pair stands in for the device: bytes go both ways, settings are applied, and exclusivity and the errors are checked;
- a made-up sysfs tree covers the Linux listing; on macOS, the machine's own IOKit registry;
- on Windows, a missing port, a device that isn't a COM port (`NUL`) and the listing. Moving bytes would need a port pair (com0com), which CI runners don't have;
- `win32.test.pi` checks what the Windows backend computes (the DCB, the timeouts, device paths, USB IDs from device instance IDs, the errors) on every system.

A pty ignores data bits and parity (the kernel forces CS8 without parity). Those bits are checked by unit tests of the termios flags instead.

## License

MIT

Welcome to the win-detect-browsers wiki!

## Browser support

v2.0.0 can detect the following browsers:

- Chrome, Chrome Canary, Chromium
- Internet Explorer 32 and 64-bit
- Firefox
- PhantomJS (via `PATH`, or installed locally or globally with `npm i phantomjs`)
- Safari
- Opera (Stable, Beta and Developer)

And theoretically, but not confirmed:

- 64-bit Chrome

## System support

v2.0.0 has been confirmed to work in the following environments. 

- Windows Server 2012 R2 (`--no-operaversions`), x86, x64, node 0.11.16, iojs 1.8.1 ([AppVeyor](https://ci.appveyor.com/project/vweevers/win-detect-browsers))
- Windows 8.1 (`--no-operaversions`), x64, node 0.12.1 ([@kostasmanionis](https://github.com/kostasmanionis), [output](https://github.com/vweevers/win-detect-browsers/issues/17#issuecomment-98481536))
- Windows 7, x86, node 0.10.35
- Windows XP Pro (`--no-operaversions`), x86, node 0.10.38, 0.11.16, 0.12.2, iojs 1.8.1  ([batch script](https://github.com/vweevers/win-detect-browsers/issues/17#issuecomment-98474632))

Additional reports are welcome. First install tape: `npm i tape tap-spec -g` (tap-spec is optional, for pretty output) and these browsers: Chrome, Firefox, Opera Stable and optionally Opera Beta and Opera Developer. Then run the functional test suite with `tape test.js | tap-spec`. If only Opera Stable is installed, run the test with `tape test.js --no-operaversions | tap-spec`. Secondly, run `win-detect-browsers` and verify the results.
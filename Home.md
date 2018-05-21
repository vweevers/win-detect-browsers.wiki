## Browser support

`win-detect-browsers` can detect the following browsers:

- Chrome 32 and 64-bit, Chrome Canary
- Chromium
- Internet Explorer 32 and 64-bit
- Firefox, Firefox Developer Edition, Firefox Nightly
- PhantomJS (via `PATH` or when installed with `npm i phantomjs[-prebuilt] [-g]`)
- Safari
- Opera (Stable, Beta and Developer)
- Maxthon
- Yandex

## System support

`win-detect-browsers` has been confirmed to work in the following environments. 

Version | Windows | Node.js  | More info
:------ | :-------|:---------|:-----------
3.0.0-rc1 | Windows Server 2012 R2 x64 | 32 & 64-bits: 6, 8, 9, 10 | [AppVeyor](https://ci.appveyor.com/project/vweevers/win-detect-browsers)
3.0.0-rc1 | Windows 10 x64 | 64-bits: 8, 10 | -
2.0.0, 2.1.0 | Windows Server 2012 R2 x64 | 32 & 64-bits: 0.11.16, 1.8.1 | [AppVeyor](https://ci.appveyor.com/project/vweevers/win-detect-browsers)
2.0.0 | Windows 8.1 x64 | 0.12.1 | [Output](https://github.com/vweevers/win-detect-browsers/issues/17#issuecomment-98481536)
2.0.0, 2.1.0 | Windows 7 x86 | 0.10.35 | -
2.0.0, 2.1.0 | Windows XP Pro | 0.10.38, 0.11.16, 0.12.2, 1.8.1 | [Batch script](https://github.com/vweevers/win-detect-browsers/issues/17#issuecomment-98474632)

*Node.js 1.x means iojs 1.x.*

### Add a new report

First run `npm test`. Requires Chrome, Firefox, IE and .NET framework to be installed. There are opt-in functional tests:

- `--opera`: requires Opera Stable, Beta ánd Developer
- `--phantomjs`: requires `npm i phantomjs-prebuilt -g`;
- `--canary`: requires Chrome Canary.

These flags can be passed to `npm test` like so: `npm test -- --opera`.

Secondly, run `win-detect-browsers` and verify the results. Then either [add your report](https://github.com/vweevers/win-detect-browsers/wiki/Home/_edit) to this wiki page or [create a new issue](https://github.com/vweevers/win-detect-browsers/issues/new) if something went wrong. Thanks!
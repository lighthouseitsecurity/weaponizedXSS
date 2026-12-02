# Display Log Message

This payload is a function that displays a provided text message, along with a timestamp, in the web browser's console output.
The resulting output is in the format `[HH:MM:SS.MLS] text message`.

Even though it does not provide anything else than console output, it provides information that is helpful during exploit development and can make payload debugging, troubleshooting and analysis easier.

```
function displayLogMsg(inputLogMsg) {
  function formatTime(inputTimeDigit, inputTotalDigits) {
    return String(inputTimeDigit).padStart(inputTotalDigits, 0);
  }
  let currentTime = new Date();
  let currentTimeHr = formatTime(currentTime.getHours(), 2);
  let currentTimeMin = formatTime(currentTime.getMinutes(), 2);
  let currentTimeSec = formatTime(currentTime.getSeconds(), 2);
  let currentTimeMsec = formatTime(currentTime.getMilliseconds(), 3);
  console.log('[' + `${currentTimeHr}:${currentTimeMin}:${currentTimeSec}.${currentTimeMsec}` + '] ' + inputLogMsg);
}
```

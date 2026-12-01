# Miscellaneous Payloads

## Is Current Page Frameable?

This payload displays the following information, related to the current page's "frameability":
* the directive of the `X-Frame-Options` HTTP response header, if applicable
* the `frame-ancestors` directive of the `Content-Security-Policy` HTTP response header's policy, if applicable
* a short generic message, if the previous headers were NOT present in the HTTP response header

The obtained information is used to determine whether the current web page can be loaded via an `iframe` in another web page and under what conditions.

More information about these directives can be found in [1].

```
fetch(window.location.href)
  .then(response => {
    let foundHeader = false;
    for (const [name, value] of response.headers) {
      if (name == 'X-Frame-Options'.toLowerCase()) {
        console.log('[*] X-Frame-Options: ' + value.trim());
        foundHeader = true;
      }
      if (name == 'Content-Security-Policy'.toLowerCase()) {
        const attributes = value.split(';');
        for (index in attributes) {
          if (attributes[index].includes('frame-ancestors')) {
            console.log('[*] Content-Security-Policy: ' + attributes[index].trim());
            foundHeader = true;
          }
        }
      }
    }
    if (!foundHeader) {
      console.log('[*] response contains NO headers (i.e. current page is frameable)');
    }
  });
```

## Display Log Message

This payload displays a specified text message in the web browser's console output, along with a timestamp.
The resulting output is in the format `[HH:MM:SS.MLS] text message`.

Even though it does not serve any additional purpose, it provides information that is helpful during exploit development, debugging/troubleshooting and analysis.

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

## References

[1] [https://portswigger.net/web-security/clickjacking#how-to-prevent-clickjacking-attacks](https://portswigger.net/web-security/clickjacking#how-to-prevent-clickjacking-attacks)

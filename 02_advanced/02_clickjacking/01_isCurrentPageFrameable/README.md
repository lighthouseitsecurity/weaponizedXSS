# [TEST] Is Current Page Frameable?

This payload displays the following information, related to the current page's "frameability":
* the directive of the `X-Frame-Options` HTTP response header [1], if applicable
* the `frame-ancestors` directive of the `Content-Security-Policy` HTTP response header's policy [2], if applicable
* a short generic message, if BOTH mentioned headers were NOT present in the HTTP response

<p align="justify">The obtained information is used to determine whether the current web page can be loaded via an <code>iframe</code> in another web page and, if so, under what conditions.</p>

## Code

* console version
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
* bookmarklet version
```
javascript:fetch(window.location.href).then(response=>{let foundHeader=false;let output='';for(const [name,value] of response.headers){if(name=='X-Frame-Options'.toLowerCase()){output+=('[*] X-Frame-Options: '+value.trim()+'\n');foundHeader=true;}if (name == 'Content-Security-Policy'.toLowerCase()){const attributes=value.split(';');for(index in attributes){if(attributes[index].includes('frame-ancestors')){output+=('[*] Content-Security-Policy: '+attributes[index].trim()+'\n');foundHeader=true;}}}}if(!foundHeader){output+=('[*] response contains NO headers (i.e. current page is frameable)');}alert(output);});
```

## References

[1] [https://portswigger.net/web-security/clickjacking#x-frame-options](https://portswigger.net/web-security/clickjacking#x-frame-options)

[2] [https://portswigger.net/web-security/clickjacking#content-security-policy-csp](https://portswigger.net/web-security/clickjacking#content-security-policy-csp)

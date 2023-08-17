The following outlines the steps in obtaining an access token from the SoundCloud website. Firefox was used for illustration, but you should be able to do it on other modern desktop browsers too.

1. Visit the SoundCloud website. Make sure you are signed out and press F12 to open up the Developer Tools.
 - Choose the Network tab.
 - Select XHR filter.
 - Enable "Persist Logs".
 - Type 'token' in the filter text box.

![image](https://github.com/patrickkfkan/soundcloud-fetch/assets/55383971/5f79cd69-120d-4294-9311-ddaca308872e)

2. Sign into SoundCloud as you normally would.
 - After signing in, you should see an entry in the Developer Tools that starts with 'token?...'. Select it.
 - Select the Response tab.
 - You should now see your access token. Right-click on the value and select Copy Value.
 - The access token has been placed in your clipboard and is valid until you sign out or SoundCloud expires it. ***Do not reveal the token to anyone!***

![image](https://github.com/patrickkfkan/soundcloud-fetch/assets/55383971/0b4e8c3a-e69f-49b3-a031-1f8683a00c96)

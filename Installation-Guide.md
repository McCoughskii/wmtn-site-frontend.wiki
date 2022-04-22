This wiki will guide you through building both the front-end and back-end for the React based website.

All guides assume you already all [Prerequisites](https://github.com/McCoughskii/wmtn-site-frontend/wiki/Installation-Guide/_edit#prerequisites)
***

**This Wiki will guide you through the following**
* [Configuring the Back-End](https://github.com/McCoughskii/wmtn-site-frontend/wiki/Back-end-Configuration)
* hosting the back-end
* configuring and building the front-end
* hosting the front-end

**Prerequisites**
* A domain name
* A web server
* A server to host a NodeJS application
* Radio Station Software that outputs an html file containing the current song, next song, and previous songs.

***

# Configuration

All the configuration is inside .env.example

### Song List Settings

The song list settings can be somewhat intimidating at first but its fairly straight forward. 

The radio station I'm working on uses StationPlaylist and will automatically output the html of the song list to my server. As long as you can reach that file via a url you're in good shape.

set the SONG_LIST_URL to the url that you have the html file output to. (If the file is being hosted locally just use that link)

The selectors are how the program will retrieve the data from the webpage.

Below is an example on how to retrieve the CSS Selector (On Firefox)

***
### This is the page we will be grabbing the data from.

![image](https://user-images.githubusercontent.com/50469234/164576114-6ab1190e-9bfa-48b2-bf2d-fc982d647b31.png)

1. Open the Dev Tools (Ctrl+Shift+I)

![image](https://user-images.githubusercontent.com/50469234/164576131-49ca26ca-201e-4316-a355-9c6aad711972.png)

2. In the inspector select the element containing the for the current song.

![image](https://user-images.githubusercontent.com/50469234/164576198-30c90fdd-e398-45d9-829a-0cd3614af920.png)

3. Copy the CSS Selector for the element.

![image](https://user-images.githubusercontent.com/50469234/164576324-983ffbd3-293f-41ea-b400-9c0656eeefde.png)

4. Paste the copied information into the SONG_LIST_CURRENT_SELECTOR field.

Repeat steps for Current Song, Next Song, and Previous Songs.





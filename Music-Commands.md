<div align="center">
<img src="https://user-images.githubusercontent.com/65330187/163131025-51c1327c-84c9-41d5-b928-2bff2a6abcda.png" />
</div>

# Welcome
Welcome to the Music Commands man page. In this section, we will learn about how to use Henrietta's different music functions. 

# Table of Contents

Command list is ordered alphabetically. Refer to the below for which command you want to understand using:
* [`/current`](#current)
* [`/disconnect`](#disconnect)
* [`/pause`](#pause)
* [`/ping`](#ping)
* [`/play`](#play)
* [`/queue`]()
* [`/resume`]()
* [`/shuffle`]()
* [`/skip`]()
* [`/stop`]()

Bad use cases for commands:
* [`Call-to-action error`](#call-to-action-error)
* [`Notice error`](#notice-error)
* [`Queue Empty Notice`](#queue-empty-notice)


## `/current`
### Description:

A command that simply returns the `Now Playing` card to the chat. It contains song metadata such as the artist, duration and from which platform the metadata was from. The title returns the name as well as the link of the song on its respective metadata platform.

### input:

Invoke as-is using the Discord Slash system. Does not accept any additional input.

### Invoke:

![](https://user-images.githubusercontent.com/65330187/163133908-13b0e8b6-d2ce-4ad6-8db7-b495a98db384.png)

### Result:

![](https://user-images.githubusercontent.com/65330187/163134020-91a52ed9-b764-4fb5-bf7b-f7a761779d95.png)

*artwork and music belong their respective owners. All rights reserved. Used for demonstration purposes only.*

### possible error scenarios:

* If the user invoked `/current` when the queue is empty and nothing is playing, Henrietta will throw a [`Queue Empty Notice`](#queue-empty-notice)

* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).

* If Henrietta is not in a voice channel, Henrietta will throw a [`Notice error`](#notice-error).




## `/disconnect`
**Description:**

Command that stops music, clears the queue, and disconnect from the voice channel in such order. Data, or lack thereof in the Queue system does not return an error. The command does not shut down Henrietta. She can be called to a voice channel again using `/play` if a user is currently active in one. 

**input:**

Invoke as-is using the Discord Slash system. Does not accept any additional input.

**Invoke:**

![](https://user-images.githubusercontent.com/65330187/163136753-1fd61700-3e3e-4b7b-90f3-7762feb239b8.png)

**Result:**

![](https://user-images.githubusercontent.com/65330187/163136831-701680f3-005e-4aa7-8654-29b9706c833f.png)

**possible error scenarios:**

* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).

* If Henrietta is not in a voice channel, Henrietta will throw a [`Notice error`](#notice-error).

## `/pause`
**Description:**

Command that pauses music playback.

**input:**

Invoke as-is using the Discord Slash system. Does not accept any additional input.

**Invoke:**

![](https://user-images.githubusercontent.com/65330187/163154440-c4b6fa7e-aefe-4bb9-827b-81c8416ec175.png)


**Result:**

![](https://user-images.githubusercontent.com/65330187/163154782-c1100af9-a185-4a02-8cb6-c377de3d3ec3.png)


**possible error scenarios:**

* If the user invoked `/pause` when the queue is empty and nothing is playing, Henrietta will throw a [`Queue Empty Notice`](#queue-empty-notice)

* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).

* If Henrietta is not in a voice channel, Henrietta will throw a [`Notice error`](#notice-error).

## `/ping`
**Description:**

A simple command to check if Henrietta is online and can receive commands.

**input:**

Invoke as-is using the Discord Slash system. Does not accept any additional input.

**Invoke:**

![](https://user-images.githubusercontent.com/65330187/163160742-8f85f189-363a-4f92-b5ed-b94743160383.png)

**Result:**

![](https://user-images.githubusercontent.com/65330187/163160946-8c2d7173-c39c-4046-824d-be34e7d13eed.png)

**possible error scenarios:**

* Henrietta doesn't respond. In which case, you should contact the administrator hosting Henrietta and restart the bot.

![](https://user-images.githubusercontent.com/65330187/163162311-f5b06006-156d-4af6-942a-c52e75affca1.png)


## `/play`
**Description:**

A command that calls Henrietta to the voice channel, parse and enqueue the input and play, in such order.

**input:**

Henrietta accepts 2 types of inputs:
* links of type `playlist` and `track` from platforms **Spotify** and **YouTube**.
    * playlist is defined as the link you share when you share a Spotify Playlist or YouTube Playlist from the site
    * track is defined as the link of the YouTube video you get from the browser or when you share a song from Spotify.
* keywords known as `queries`. Queries are what you enter into the search bar of a browser, YouTube or Google.

Henrietta does not support links from SoundCloud, Deezer, Apple Music or any other platform except Spotify and YouTube.

**Invoke:**

* By Spotify Track link:

![](https://user-images.githubusercontent.com/65330187/163165955-4697fdac-21cf-4c71-a88e-f4205ceb317b.png)

* By Spotify Playlist Link:

![](https://user-images.githubusercontent.com/65330187/163166223-7d94a8d6-60a5-4a50-9b65-0ebdbed5bea7.png)

* By YouTube Video link:

![](https://user-images.githubusercontent.com/65330187/163166472-4cb080cc-48d3-4276-842b-988eb53190f0.png)

* By YouTube Playlist link:

![](https://user-images.githubusercontent.com/65330187/163166712-94ebc440-6d3f-4518-bedb-99bc133d46c5.png)

* By query or keywords or search

![](https://user-images.githubusercontent.com/65330187/163166886-5d86f0fa-da80-4155-8641-a72b544516d2.png)

**Result:**

The `Enqueue` card will change depending on the type of search you have entered. Henrietta has different cards for both playlists and tracks. The `Now Playing` card will automatically show when a track is played.

![Screen Shot 2022-04-13 at 7 05 03 PM](https://user-images.githubusercontent.com/65330187/163167160-84282a29-672c-4f12-a297-0cbf64c315ab.png)

**possible error scenarios:**

* If the invoker tried entering a platform that is not supported, Henrietta will throw an Unsupported Error:

![](https://user-images.githubusercontent.com/65330187/163167800-dc2dc976-e52a-4862-8d2c-f40947d649ed.png)

* If the invoker leaves the input field empty, Discord will not allow you to pass the command: 

![](https://user-images.githubusercontent.com/65330187/163167918-e5f9d5bf-3037-46a3-829b-05e689513b66.png)


* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).


## `title`
**Description:**

**input:**

**Invoke:**

**Result:**

**possible error scenarios:**

## `title`
**Description:**

**input:**

**Invoke:**

**Result:**

**possible error scenarios:**

## `Call-to-Action Error`
**Description:**

Is a type of error that is returned to the chat when the invoker is not connected to a voice channel. The error will not crash Henrietta. It will prompt the invoker to connect to a voice channel.

**example:**

![](https://user-images.githubusercontent.com/65330187/163147158-b73f0b42-7eb4-4c0b-bcf6-07f6d9a707df.png)

## `Notice Error`
**Description:**

Is a type of error that is returned to the chat when Henrietta is not connected to a voice channel and thus, cannot execute the command. She can be called to a voice channel by invoking `/play`.

**example:**

![](https://user-images.githubusercontent.com/65330187/163146308-fe51b6eb-f5ea-4e13-bc97-f8f436ec7937.png)

## `Queue Empty Notice`
**Description:**

Is a type of notice returned to the chat when the Queue is empty. 

**example:**

![](https://user-images.githubusercontent.com/65330187/163146739-f265669b-b8da-41a1-9c27-edbf30bef8a8.png)




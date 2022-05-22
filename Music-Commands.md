<div align="center">
<img src="https://user-images.githubusercontent.com/65330187/163131025-51c1327c-84c9-41d5-b928-2bff2a6abcda.png" />
</div>

# Welcome
Welcome to the Music Commands man page. In this section, we will learn about how to use Henrietta's different music functions. 

# Table of Contents

For the TL;DR:
* [`Command Overview`](#command-overview)

Command list is ordered alphabetically. Refer to the below for which command you want to understand using:
* [`/current`](#current)
* [`/disconnect`](#disconnect)
* [`/pause`](#pause)
* [`/ping`](#ping)
* [`/play`](#play)
* [`/queue`](#queue)
* [`/resume`](#resume)
* [`/shuffle`](#shuffle)
* [`/skip`](#skip)
* [`/stop`](#stop)

Bad use cases for commands:
* [`Call-to-action error`](#call-to-action-error)
* [`Notice error`](#notice-error)
* [`Queue Empty Notice`](#queue-empty-notice)



## `Command Overview`

### Description
This is the TL;DR section of the commands page. Read this to get an overview of what each command does.

### Overview
* [`/current`](#current) - prints the 'Now Playing' card to the chat.
* [`/disconnect`](#disconnect) - clears the queue, stops the music, and disconnect from the channel in such order.
* [`/pause`](#pause) - pauses the current track.
* [`/ping`](#ping) - Check to see if Henrietta is responding to commands.
* [`/play`](#play) - Play music. Accepts YouTube and Spotify links, as well as search queries.
* [`/queue`](#queue) - Displays the queue to the chat. Has an optional subcommand to clear the queue without stopping music
* [`/resume`](#resume) - resumes the current track.
* [`/shuffle`](#shuffle) - Shuffles the queue.
* [`/skip`](#skip) - Skip towards the next song. Can skip to a certain song down the line.
* [`/stop`](#stop) - stops the music, and clears the queue in such order.


## `/current`
### Description

A command that simply returns the `Now Playing` card to the chat. It contains song metadata such as the artist, duration and from which platform the metadata was from. The title returns the name as well as the link of the song on its respective metadata platform.

### input

Invoke as-is. Does not accept any additional input.

### Invoke

![](https://user-images.githubusercontent.com/65330187/163133908-13b0e8b6-d2ce-4ad6-8db7-b495a98db384.png)

### Result

![](https://user-images.githubusercontent.com/65330187/163134020-91a52ed9-b764-4fb5-bf7b-f7a761779d95.png)

*artwork and music belong their respective owners. All rights reserved. Used for demonstration purposes only.*

### possible error scenarios

* If the user invoked `/current` when the queue is empty and nothing is playing, Henrietta will throw a [`Queue Empty Notice`](#queue-empty-notice)

* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).

* If Henrietta is not in a voice channel, Henrietta will throw a [`Notice error`](#notice-error).




## `/disconnect`
### Description

Command that stops music, clears the queue, and disconnect from the voice channel in such order. Data, or lack thereof in the Queue system does not return an error. The command does not shut down Henrietta. She can be called to a voice channel again using `/play` if a user is currently active in one. 

### input

Invoke as-is. Does not accept any additional input.

### Invoke

![](https://user-images.githubusercontent.com/65330187/163136753-1fd61700-3e3e-4b7b-90f3-7762feb239b8.png)

### Result

![](https://user-images.githubusercontent.com/65330187/163136831-701680f3-005e-4aa7-8654-29b9706c833f.png)

### possible error scenarios

* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).

* If Henrietta is not in a voice channel, Henrietta will throw a [`Notice error`](#notice-error).

## `/pause`
### Description

Command that pauses music playback.

### input

Invoke as-is. Does not accept any additional input.

### Invoke

![](https://user-images.githubusercontent.com/65330187/163154440-c4b6fa7e-aefe-4bb9-827b-81c8416ec175.png)


### Result

![](https://user-images.githubusercontent.com/65330187/163154782-c1100af9-a185-4a02-8cb6-c377de3d3ec3.png)


### possible error scenarios

* If the user invoked `/pause` when the queue is empty and nothing is playing, Henrietta will throw a [`Queue Empty Notice`](#queue-empty-notice)

* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).

* If Henrietta is not in a voice channel, Henrietta will throw a [`Notice error`](#notice-error).

## `/ping`
### Description

A simple command to check if Henrietta is online and can receive commands.

### input

Invoke as-is. Does not accept any additional input.

### Invoke

![](https://user-images.githubusercontent.com/65330187/163160742-8f85f189-363a-4f92-b5ed-b94743160383.png)

### Result

![](https://user-images.githubusercontent.com/65330187/163160946-8c2d7173-c39c-4046-824d-be34e7d13eed.png)

### possible error scenarios

* Henrietta doesn't respond. In which case, you should contact the administrator hosting Henrietta and restart the bot.

![](https://user-images.githubusercontent.com/65330187/163162311-f5b06006-156d-4af6-942a-c52e75affca1.png)


## `/play`
### Description

A command that calls Henrietta to the voice channel, parse and enqueue the input and play, in such order.

### input

The `/play` command accepts 2 types of inputs:
* links of type `playlist` and `track` from platforms **Spotify** and **YouTube**.
    * playlist is defined as the link you share when you share a Spotify Playlist or YouTube Playlist from the site
    * track is defined as the link of the YouTube video you get from the browser or when you share a song from Spotify.
* keywords known as `queries`. Queries are what you enter into the search bar of a browser, YouTube or Google.

Henrietta does not support links from SoundCloud, Deezer, Apple Music or any other platform except Spotify and YouTube.

### Invoke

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

### Result

The `Enqueue` card will change depending on the type of search you have entered. Henrietta has different cards for both playlists and tracks. The `Now Playing` card will automatically show when a track is played.

![Screen Shot 2022-04-13 at 7 05 03 PM](https://user-images.githubusercontent.com/65330187/163167160-84282a29-672c-4f12-a297-0cbf64c315ab.png)

### possible error scenarios

* If the invoker tried entering a platform that is not supported, Henrietta will throw an Unsupported Error:

![](https://user-images.githubusercontent.com/65330187/163167800-dc2dc976-e52a-4862-8d2c-f40947d649ed.png)

* If the invoker leaves the input field empty, Discord will not allow you to pass the command: 

![](https://user-images.githubusercontent.com/65330187/163167918-e5f9d5bf-3037-46a3-829b-05e689513b66.png)


* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).


## `/queue`
### Description

Returns the data in the queue list, maps the number to the track, then display it to the chat. The number before the track title can be used as an optional input to `/skip`.

### input

The `/queue` command has two subcommands: `page` accepting values of type number and `clear` accepting values of type boolean.

`Page`
* If the invoker does not specify a number value, the command defaults to page `1` and will not return an error.
* the number indicates which part of the queue you want to view. 
* A Queue page will contain 10 songs per page. 

`Clear`
* If the `clear` subcommand is invoked, it will clear the list without stopping the current track.
* If the invoker selected `False` the command will default to displaying page 1 of the queue.

### Invoke

* Without entering a page number. The command will still push through, defaulting to page `1`.

![](https://user-images.githubusercontent.com/65330187/163172009-f167e433-8a94-4a77-bad6-e822dcf5bf96.png)

* With entering a page number

![](https://user-images.githubusercontent.com/65330187/163172131-f3bf35b9-61d8-455f-b39b-7da4a370ad33.png)

* When clear is invoked, Discord will ask you to click either `True` or `False`.

![](https://user-images.githubusercontent.com/65330187/169684500-df1c49be-df28-44cc-89c1-b1db69cbc7f8.png)

### Result

* Top of queue shows the currently playing and the next songs in the list:

![](https://user-images.githubusercontent.com/65330187/163173228-13c2d5ac-9bd7-4d7d-b1d6-3f44b1f04c47.png)

* Bottom row indicates the page number:

![](https://user-images.githubusercontent.com/65330187/163173288-09eb6fc1-b5bd-4ca5-9e49-9d75e02b2ba1.png)

* when invoked with a number, it will the display the page with each song's appropriate position in the queue:

![](https://user-images.githubusercontent.com/65330187/163173620-9c93c2aa-c63a-4374-a56a-8658c3444edc.png)

* Clear is invoked

![](https://user-images.githubusercontent.com/65330187/169684599-64acbec3-efc2-407f-9915-ce79a8723241.png)

### possible error scenarios

* When the invoker enters a number that is bigger than the total page number, Henrietta will throw an Invalid Number Error.

![](https://user-images.githubusercontent.com/65330187/163173883-1dddbd7f-acf6-41ad-b9e4-7b8eb3177742.png)

* If the user invoked `/queue` when the queue is empty and nothing is playing, Henrietta will throw a [`Queue Empty Notice`](#queue-empty-notice)

* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).

* If Henrietta is not in a voice channel, Henrietta will throw a [`Notice error`](#notice-error).

## `/resume`
### Description

A simple command that resumes a track if it is currently paused.

### input

Invoke as-is. Does not accept any additional input.

### Invoke

![](https://user-images.githubusercontent.com/65330187/163174726-7a93fcb9-6d37-413b-86ea-2f311c64a628.png)

### Result

![](https://user-images.githubusercontent.com/65330187/163174797-51cfa9b9-175e-4db4-b2a2-b2d517a66254.png)

### possible error scenarios

* If the user invoked `/resume` when the queue is empty and nothing is playing, Henrietta will throw a [`Queue Empty Notice`](#queue-empty-notice)

* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).

* If Henrietta is not in a voice channel, Henrietta will throw a [`Notice error`](#notice-error).

## `/shuffle`
### Description

A simple command that will shuffle the queue.

### input

Invoke as-is. Does not accept any additional input.

### Invoke

![](https://user-images.githubusercontent.com/65330187/163175238-9cefca8a-a2de-49ab-b087-5f00adeb72a3.png)

### Result

* If the shuffle is successful, it will return the following:

![](https://user-images.githubusercontent.com/65330187/163175633-7f80725b-aff2-4961-b450-0117de2c5af6.png)

* Comparison

<table>
  <tr>
    <th>Before</th>
    <th>After</th>
  </tr>
  <tr>
    <td><img src="https://user-images.githubusercontent.com/65330187/163175510-df26f93e-ca53-4f44-93a9-69b4a680de90.png" /></td>
    <td><img src="https://user-images.githubusercontent.com/65330187/163175569-1ef031d0-eefd-4d4a-a120-dcd861743c3c.png" /></td>
</table

### possible error scenarios

* If the user invoked `/shuffle` when the queue is empty and nothing is playing, Henrietta will throw a [`Queue Empty Notice`](#queue-empty-notice)

* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).

* If Henrietta is not in a voice channel, Henrietta will throw a [`Notice error`](#notice-error).

## `/skip`
### Description

A command that skips to the next track *or* to a specified track down the list.

### input

The `/skip` command accepts one input of type `number`.
* Where `Number` refers to the number before the track title in the queue.
* If the invoker does not enter a number, the command will default to `1` and skip to the next song.
* It is recommend to use this command in conjunction with `/queue` to find out which song you would like to skip towards.

### Invoke

* For next song only:

![](https://user-images.githubusercontent.com/65330187/163176646-ee55ff6b-a532-4864-99ec-3bdc1c8cc3ef.png)

* For a certain track:

![](https://user-images.githubusercontent.com/65330187/163176966-89a5fe80-ffcc-4812-9364-08b7e4fe646d.png)

### Result

* If a skip is successful, Henrietta will return the following:

![](https://user-images.githubusercontent.com/65330187/163177258-dcd35edd-d3d5-4fe8-9d25-2ed8a3e1d4e9.png)

* The Queue for reference:

![](https://user-images.githubusercontent.com/65330187/163177050-614af8b9-f8cf-46b0-8b50-9d5ad938f12f.png)

* Skip when a number is entered:

![](https://user-images.githubusercontent.com/65330187/163177452-9600ab0f-d974-438f-81ae-4df910406aeb.png)


### possible error scenarios

* If the invoker tries to skip towards a number that is bigger than the length of the queue, Henrietta will return a Queue Error

![](https://user-images.githubusercontent.com/65330187/163177761-fba7ef85-0fea-4b12-9dad-d8578df1916b.png)

* If the user invoked `/skip` when the queue is empty and nothing is playing, Henrietta will throw a [`Queue Empty Notice`](#queue-empty-notice)

* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).

* If Henrietta is not in a voice channel, Henrietta will throw a [`Notice error`](#notice-error).

## `/stop`
### Description

Is a command that stops the current music and clears the queue. Be careful of this command, this will stop the current music **and** the queue. Use `/skip` or `/skip towards` to stop the current track and skip to another one.

### input

Invoke as-is. Does not accept any additional input.

### Invoke

![](https://user-images.githubusercontent.com/65330187/163178437-d1a2690a-da56-4d8f-b620-89f38299ab02.png)


### Result

![](https://user-images.githubusercontent.com/65330187/163178488-aaecff24-2f29-4cfb-a14b-e4f7625837b8.png)


### possible error scenarios

* If the user invoked `/stop` when the queue is empty and nothing is playing, Henrietta will throw a [`Queue Empty Notice`](#queue-empty-notice)

* If the invoker is not in a voice channel, Henrietta will throw a voice connection [`Call-to-action error`](#call-to-action-error).

* If Henrietta is not in a voice channel, Henrietta will throw a [`Notice error`](#notice-error).


## `Call-to-Action Error`
### Description

Is a type of error that is returned to the chat when the invoker is not connected to a voice channel. The error will not crash Henrietta. It will prompt the invoker to connect to a voice channel.

### example

![](https://user-images.githubusercontent.com/65330187/163147158-b73f0b42-7eb4-4c0b-bcf6-07f6d9a707df.png)

## `Notice Error`
### Description:

Is a type of error that is returned to the chat when Henrietta is not connected to a voice channel and thus, cannot execute the command. She can be called to a voice channel by invoking `/play`.

### example

![](https://user-images.githubusercontent.com/65330187/163146308-fe51b6eb-f5ea-4e13-bc97-f8f436ec7937.png)

## `Queue Empty Notice`
### Description

Is a type of notice returned to the chat when the Queue is empty. 

### example

![](https://user-images.githubusercontent.com/65330187/163146739-f265669b-b8da-41a1-9c27-edbf30bef8a8.png)




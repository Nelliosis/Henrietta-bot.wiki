<div align="center">
<img src="https://user-images.githubusercontent.com/65330187/163131025-51c1327c-84c9-41d5-b928-2bff2a6abcda.png" />
</div>

# Welcome
Welcome to the Music Commands man page. In this section, we will learn about how to use Henrietta's different music functions. 

# Table of Contents
List is ordered alphabetically. Refer to the below for which command you want to understand using:
* [/current](#current)
* [/disconnect]()
* [/pause]()
* [/ping]()
* [/play]()
* [/queue]()
* [/resume]()
* [/shuffle]()
* [/skip]()
* [/stop]()

## `/current`
**Description:**

A command that simply returns the `Now Playing` card to the chat. It contains song metadata such as the artist, duration and from which platform the metadata was from. The title returns the name as well as the link of the song on its respective metadata platform.

**input:**

Invoke as-is using the Discord Slash system. Does not accept any additional input.

**Invoke:**

![current1](https://user-images.githubusercontent.com/65330187/163133908-13b0e8b6-d2ce-4ad6-8db7-b495a98db384.png)

**Result:**

![current2](https://user-images.githubusercontent.com/65330187/163134020-91a52ed9-b764-4fb5-bf7b-f7a761779d95.png)

*artwork and music belong their respective owners. All rights reserved. Used for demonstration purposes only.*

**possible error scenarios:**

* If the user invoked `/current` when the queue is empty and nothing is playing, Henrietta will throw an operational notice.

![curerror1](https://user-images.githubusercontent.com/65330187/163146739-f265669b-b8da-41a1-9c27-edbf30bef8a8.png)

* If the invoker is not in a voice channel, Henrietta will throw a voice connection call-to-action error.

![curerror2](https://user-images.githubusercontent.com/65330187/163147158-b73f0b42-7eb4-4c0b-bcf6-07f6d9a707df.png)


* If Henrietta is not in a voice channel, Henrietta will throw a notice error.

![curerror3](https://user-images.githubusercontent.com/65330187/163146308-fe51b6eb-f5ea-4e13-bc97-f8f436ec7937.png)


## `/disconnect`
**Description:**

Command that stops music, clears the queue, and disconnect from the voice channel in such order. Data, or lack thereof in the Queue system does not return an error. The command does not shut down Henrietta. She can be called to a voice channel again using `/play` if a user is currently active in one. 

**input:**

Invoke as-is using the Discord Slash system. Does not accept any additional input.

**Invoke:**

![discon1](https://user-images.githubusercontent.com/65330187/163136753-1fd61700-3e3e-4b7b-90f3-7762feb239b8.png)

**Result:**

![discon2](https://user-images.githubusercontent.com/65330187/163136831-701680f3-005e-4aa7-8654-29b9706c833f.png)

**possible error scenarios:**

* If the invoker is not in a voice channel, Henrietta will throw a voice connection call-to-action error. 

![disconerror1](https://user-images.githubusercontent.com/65330187/163139555-bae8032f-5c4c-46c2-a4ff-b9813269b9ed.png)

* If Henrietta is not in a voice channel, Henrietta will throw a notice error.

![disconerror2](https://user-images.githubusercontent.com/65330187/163139474-a308f1c0-a5ee-4386-a580-37f390945d28.png)

## `title`
**Description:**

**input:**

**Invoke:**

**Result:**


<div align="center">
<img src="https://user-images.githubusercontent.com/65330187/164173185-3fefbe3a-5fdf-4fac-bc1d-07f932162eb7.png" />
</div>


# Welcome
Welcome to the Poll & Schedule man page. In this section, we will describe the poll and schedule commands in detail and with examples.

# Table of Contents

* [Poll](#poll)
* [Schedule](#schedule)

## Poll
### Description

A simple polling function that currently supports a 'yes or no' question.

### Input

Accepts a sentence of type `string`. Input any yes-or-no question you have and this will be the title of the poll.


### Invoke

![](https://user-images.githubusercontent.com/65330187/164174012-1d24c2ce-b137-4e85-ab35-d4848971349c.png)

### Result

![](https://user-images.githubusercontent.com/65330187/164174137-c1bed139-360f-496f-b09d-dc7ed71cd419.png)

### Possible Error Scenarios

* If the Henrietta is down, the bot will not respond as follows:

![](https://user-images.githubusercontent.com/65330187/164174429-dc026088-ce72-4fed-a029-c180bec708c7.png)

In which case, report to the administrator in charge of Henrietta and restart the bot.

<br>

* No `string` input. Discord will not allow the command to pass through without an input, as follows:

![](https://user-images.githubusercontent.com/65330187/164174722-c390dc5c-880a-4518-a321-a092178ef7ae.png)



## Schedule
### Description

A simple command that returns a link to create an event in Google Calendar. The link will simply lead you towards the event creation window in Google Calendar. If there is no user logged into Google, the browser will lead you towards signing in. If a user is signed in, the browser will lead you towards the event creation window.

### Privacy Notice

I copied this link when I tried creating a google calendar event and left everything blank. The link itself is from Google. Nothing is taken nor stored by Henrietta. It simply saves you the extra steps of opening your browser and typing in calendar.google.com.

### Note

This command is in active development and will support event creation via discord PM in the future.

### Input

Accepts no additional input. Invoke as-is.

### Invoke

![](https://user-images.githubusercontent.com/65330187/164175131-9ea26e45-6ced-477e-8ee9-10912c644f56.png)

### Result

![](https://user-images.githubusercontent.com/65330187/164175250-c27784da-e93c-4c9e-b78b-f33440575da2.png)


### Possible Error Scenarios

* If the Henrietta is down, the bot will not respond as follows:

![](https://user-images.githubusercontent.com/65330187/164176029-19b9f2d8-b799-4c0e-a2cd-b90735a69dfc.png)

In which case, report to the administrator in charge of Henrietta and restart the bot.


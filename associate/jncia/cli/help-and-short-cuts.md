# Help and Short Cuts

## Switching Between Operational and Configuration Modes

The Operational and Configuration modes will be dealt with in more detail in the next section, however we need to be able to request for help if we get stuck as well as being able to do things quicker without hammering the keyboard until death takes us over!

*   **The 'co' command or 'edit'**&#x20;

    * When we access the Juniper device for the first time, we will either be in UNIX mode or already in  Operational mode depending if you are logging in as a user or as root.
    * The initial command to run if in UNIX mode is **$ cli**
    * To move between operational and configuration mode use **'configuration'** or **co**


* The **run** command allows you to issue CLI operational mode commands while in configuration mode. Just add the run keyword before any operational mode command you want to execute while you are inside configuration mode.

## Using Keystroke Shortcuts

*   **All standard \*NIX commands supported**

    * Go to next in command history  ------------------------------>Down arrow or Ctrl+n
    * Go to previous in command history ------------------------>Up arrow or Ctrl+p
    * Go to beginning of line -------------------------------------------->Ctrl+a
    * Go to end of line ------------------------------------------------------>Ctrl+e
    * Go back one character -------------------------------------------->Ctrl+b
    * Go forward one character --------------------------------------->Ctrl+f
    * Go backward one word ------------------------------------------->Esc+b
    * Go forward one word ---------------------------------------------->Esc+f
    * Delete character over cursor ----------------------------------->Ctrl+d
    * Delete word after cursor ----------------------------------------->Esc+d
    * Delete word before cursor -------------------------------------->Esc+backspace
    * Delete text from the cursor to end of the line --------->Ctrl+k
    * Delete the line behind cursor ---------------------------------->Ctrl+u
    * Paste the deleted text at cursor ----------------------------->Ctrl+y


*   **Command Completion**

    * Space-bar – completes most CLI commands unless ambiguity
    * Tab – not only completes CLI commands but also filenames, user-defined variables etc


* **Getting Help**
  *    ? – query the command line – what comes next
  *   On board documentation – Help files divided into 5 major categories. Can access these in both command modes (Operational and Configuration)

      * &#x20;**`help apropos`&#x20;**_**-**_ displays help about a ‘text-string’ in a statement or command name. Helpful when you remember a portion of a command
        * \[edit] user@juniper-router# _**help apropos host-name**_
      * **`help reference`** _**-**_ help with config syntax. Once you know what a certain command does and when to use it, you can view the actual syntax and possible options
        * `user@juniper-router>`` `**`help reference interfaces address`**
      * **`help syslog`&#x20;**_**-**_ displays information on specific syslog events
      * **`help tip`&#x20;**_**-**_ provides random tips for using the CLI
      * **`help topic`&#x20;**_**-**_ displays usage guidelines for configuration statements


* **Pipe and More**
  * You can change how the CLI displays the output using the 'pipe' **|** and '**more**'
    *      `root> request support information`` `**`|`**` ``save /var/log/<filename>`
    * `root> show configuration | display set`

![](<../../../.gitbook/assets/image (127).png>)

## show | compare rollback 1

(Lets say we want to remove the bgp configuration but keep eveything else copy thebconfiguration into notepad, at all the + deltas chnage to a - (delete anythung else in the configuration you dont want to remove) and then copy it and then issue the command

Load patch terminal

***

lets look at replace pattern - if we do a show protocols

rsvp { interface ge-0/0/0.2; } mpls { interface ge-0/0/2.0 } bgp { group RR { type internal; neighbor 10.0.1.1 } } ospf { area 0.0.0.0 { interface ge-0/0/0.2

We can see that the interface ge-0/0/0.2 is shownmultipke times , rsvp, mpls and ospf. lest say we want to move this ge-0/0/0.5 - we could use the "rename"command butthat would mean we would have to go into each hierachy and write that out multipletimes We will do a "replace pattern" - BUT!! This will only occur at which everstanza you are in and downwards so best to go to the root hierarch and run it fro there !!

## replace pattern ge-0/0/2 with ge-0/0/5

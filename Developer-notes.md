[Known Issues](https://github.com/lnxg33k/webhandler/wiki/Known-Issues)
# ToDo List
### Work on enumeration/"loot" functions
    -> @enum software (checks to see what is installed. E.g. gcc, nc, python, perl, ruby, mysql etc)
    -> @enum php (checks to php settings, e.g. safe mode enabled)
    -> @enum password (search www-root for "passw{,or}d(| |\t)=(| |\t)('|")*('|")")
    -> @enum wordpress (could be any "known" web app - settings and functions from that)
    -> @enum ip (have fun fun stuff with ipv6)
    -> http://g0tmi1k.blogspot.co.uk/2011/08/basic-linux-privilege-escalation.html
    -> http://pentestmonkey.net/tools/audit/unix-privesc-check
### "stealth"/"encode" communication
    -> export HISTFILE=/dev/null
    -> *cough*base64*cough*
### Windows support
    -> Client (Powershell)
    -> Server (Commands)
    -> Reverse connection (Commands)
    -> Theme (C:\ instead of <user>@<path>)
### Backdoor
    -> Create a while loop to forever connect back to attacker (every 5 mins?)
    -> Tested a few backdoors methonds out - need to finish testing the rest ASAP
### Multiple sessions
    -> ...Like Metasploit
    -> Support "cookie" method
    -> LFI to shell
### Handling/Logging
    -> Enable 'Tab Complete' on commands
    -> Log all commands entered (e.g. @history to file)
    -> Log the display to a file (e.g. |tee to file)
### Banner
    -> "refresh" the commands which are displayed in the banner    
### Post Exploitation
    -> Interesting files (e.g. "@enum history")
    -> Inject BeEF
    -> Install PHP code page (thus PHP meterpeter) <- "@enum writable" if we have permission
    -> Web Proxy - get to internal network? (http://laudanum.inguardians.com)
### Brute Force
    -> MySQL 
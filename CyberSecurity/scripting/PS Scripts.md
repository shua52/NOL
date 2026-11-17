#scripting #cybersecurity 
## log 
- 2026-10-15 first scripts that are in offsec

```table-of-contents
```

# Notes By Date (NBD)

## 2026-10-15

### execution policy 

why does the silliest thing give an error

- safety feture that controls  conditons to wich it loads and configures files
- it helps with malicious scripts
	- bypassing it is cruicial to create effective malware in windows
- it functions similarly to how groups would on linux
	- you can set it by user group or machine wide and is probably highly tunable

>[!QUOTE]
The execution policy isn't a security boundary, it's defense in depth.

has gotta win coperate slop line of the year... 

anyway heres the [docs page](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.6) 
#### disable that pls


>[!QUOTE]
>Since aliases and shorthand are popular in PowerShell, we could also write substitute -ExecutionPolicy with -exec or -ep. This is often the preferred syntax. 
 -- offsec

## 2026-10-16 [[troubleshooting scripts]] 

### execution policy cont. 
can be set to up to 7 values.

>[!NOTE] 
>Exection via double click is diabled to stop silly fellas in it from acidentally clicking a root kit and burning down your facilitys servers

lets talk default 

> [!QUOTE] OFFSEC
> the default policy for windows machines is *Restricted* the default for servers is *Remote Signed* 

### remote Signed mode




# Scripts

# Functions



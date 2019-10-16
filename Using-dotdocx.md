# Here is a step by step process for setting up dotdocx.
1. Get the latest JRE for your system. Also make sure if you're on Linux that you have some sort of desktop environment.
2. Download latest [release](https://github.com/docx00/dotdocx/releases).
3. Extract `dotdocx.zip` and double click `dotdocx.jar`.

# Congratulations!
You have now opened dotdocx. But if you want to be a watch party host, there needs to be a few more steps involved in this. There needs to be some sort of [streaming software such as OBS](https://obsproject.com/) to stream your desktop. Go ahead and set this up, and when you launch dotdocx and select `Host`, a server key will be copied to your clipboard.

# Java Arguments
**nogui** - starts dotdocx in nogui mode, offers a command line experience of Lanterna fails to work.

*ex:*`javaw -jar dotdocx.jar nogui`
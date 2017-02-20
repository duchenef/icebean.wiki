In Mandarin M3, the copy/paste feature uses Unix-like end of line characters (LF) while Windows uses CRLF. Pasting a field directly into Mandarin therefore requires a conversion from CRLF (what's copied to the clipboard by the Icebean) to LF (what Mandarin can use).

This can be achieved by installing a free software called ClipboardFusion ([https://www.clipboardfusion.com](https://www.clipboardfusion.com)) which accepts Macros that can perform this task: 

Recommended settings: CTRL+SPACE as the hot key (replaces CTRL-V in Mandarin)

Macro:
---------------------------------
Replace Windows EOL with Unix EOL
---------------------------------
using System;

public static class ClipboardFusionHelper
{
    public static string ProcessText(string text)
    {
    text = text.Replace("\r\n","\n");
    BFS.Clipboard.PasteText(text);
	 return text;
    }
}
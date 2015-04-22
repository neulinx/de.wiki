# Welcome

Welcome to your wiki! This is the default page we've installed for your convenience. Go ahead and edit it.

## Wiki features

This wiki uses the [Markdown][1] syntax.

The wiki itself is actually a git repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately.

Go ahead and try:

\`\`\`
$ git clone https://neulinx@bitbucket.org/neulinx/de.git/wiki
\`\`\`

Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones.

## Syntax highlighting


You can also highlight snippets of text (we use the excellent [Pygments][2] library).

Here's an example of some Python code:

\`\`\`
# !python

def wiki\_rocks(text):
	formatter = lambda t: "funky"+t
	return formatter(text)
\`\`\`


You can check out the source of this page to see how that's done, and make sure to bookmark [the vast library of Pygment lexers][3], we accept the 'short name' or the 'mimetype' of anything in there.
Have fun!

[1]:	http://daringfireball.net/projects/markdown/
[2]:	http://pygments.org/
[3]:	http://pygments.org/docs/lexers/
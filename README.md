# Variadex release feed

Public Velopack update feed and application catalog for the Variadex launcher.
The private source repository publishes version metadata, installers, and packages here.
Keep prior release assets so existing delta updates remain usable.

`catalog.json` controls which apps appear in Discover. Add an entry there, and point
`repo` to a public GitHub repository that contains the app's Releases. The launcher
downloads the ZIP asset selected by `asset` and starts the executable named by `exe`.

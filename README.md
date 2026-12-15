# wClient

A custom launcher for Minecraft: Java Edition.

## What it does

- Lets players sign in with their Microsoft account
- Downloads official, unmodified game files from Mojang's servers
- Launches the game with the player's own profile

## Authentication

wClient uses the standard Microsoft login flow for Minecraft:

1. Microsoft OAuth 2.0 (public client, personal accounts only)
2. Xbox Live authentication
3. XSTS authorization
4. Minecraft Services login

Only players who own Minecraft: Java Edition can sign in. wClient does not bypass ownership checks, and it does not store or transmit your Microsoft password. Login tokens are kept locally on your own device.

## Status

Early development. Planned features and releases will be added here.

## Disclaimer

wClient is an unofficial project and is not affiliated with, endorsed by, or associated with Mojang Studios or Microsoft. Minecraft is a trademark of Mojang Studios.

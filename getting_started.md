# Getting Started

This page provides basic information on how to get started with the Twitch extension in your GameMaker project.

## Authentication

**Twitch Reference**: [Authentication](https://dev.twitch.tv/docs/authentication/)

To authenticate with Twitch, use [twitch_auth](auth#twitch_auth) or [twitch_auth_from_cache](auth#twitch_auth_from_cache):

```gml
twitch_auth(TWITCH_SCOPE_USER_EDIT,,,
    function(_data)
    {
        show_debug_message("Authentication Successful!");
    },
    function(_data)
    {
        show_debug_message("Authentication Failed.");
    }
);
```

Pass the [Scopes](https://dev.twitch.tv/docs/authentication/scopes/) to [twitch_auth](auth#twitch_auth) as well as a success callback and failure callback function.

> [!NOTE]
>
>  The Twitch extension automatically refreshes the token periodically, so in general you shouldn't need to call [twitch_auth_refresh_token](auth#twitch_auth_refresh_token) manually.

## Callback Functions

The Twitch extension uses [callback functions](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Overview/Method_Variables.htm) that you pass to the functions (rather than async events). Functions take a **success** callback and a **failure** callback. The **success** callback is called if the function succeeds, the **failure** callback is called if it fails. These functions take a single parameter that holds the data returned by Twitch. In the extension you access this as a [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm). See the **success** callback of a function for detailed information on the data it returns.
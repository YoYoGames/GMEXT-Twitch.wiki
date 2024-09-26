<a id="top"></a>

# **Whispers**

## Functions

These are the functions of this module:

* [twitch_whispers_send_whisper](whispers#twitch_whispers_send_whisper)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_whispers_send_whisper

**Twitch Endpoint:** [Send Whisper](https://dev.twitch.tv/docs/api/reference/#send-whisper)

This function sends a whisper message to the specified user.

> [!NOTE]
>
>  The user sending the whisper must have a verified phone number (see the **Phone Number** setting in your [Security and Privacy](https://www.twitch.tv/settings/security) settings).

> [!NOTE]
>
>  The API may silently drop whispers that it suspects of violating Twitch policies. (The API does not indicate that it dropped the whisper; it returns a 204 status code as if it succeeded.)

**Rate Limits:** You may whisper to a maximum of 40 unique recipients per day. Within the per day limit, you may whisper a maximum of 3 whispers per second and a maximum of 100 whispers per minute.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_USER_MANAGE_WHISPERS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_whispers_send_whisper(from_user_id, to_user_id, message, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|from_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the user sending the whisper. This user must have a verified phone number. This ID must match the user ID in the user access token.|
|to_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the user to receive the whisper.|
|message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The whisper message to send. The message must not be empty.<br><br>The maximum message lengths are:<br><br>* 500 characters if the user you're sending the message to hasn't whispered you before.<br>* 10,000 characters if the user you're sending the message to has whispered you before.<br><br>Messages that exceed the maximum length are truncated.|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Triggered if the request succeeded|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Triggered if the request failed|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on success. It has no response body.

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>
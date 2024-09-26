<a id="top"></a>

# **Moderation**

## Functions

These are the functions of this module:

* [twitch_moderation_check_automod_status](moderation#twitch_moderation_check_automod_status)
* [twitch_moderation_manage_held_automod_messages](moderation#twitch_moderation_manage_held_automod_messages)
* [twitch_moderation_get_automod_settings](moderation#twitch_moderation_get_automod_settings)
* [twitch_moderation_update_automod_settings](moderation#twitch_moderation_update_automod_settings)
* [twitch_moderation_get_banned_users](moderation#twitch_moderation_get_banned_users)
* [twitch_moderation_ban_user](moderation#twitch_moderation_ban_user)
* [twitch_moderation_unban_user](moderation#twitch_moderation_unban_user)
* [twitch_moderation_get_unban_requests](moderation#twitch_moderation_get_unban_requests)
* [twitch_moderation_resolve_unban_requests](moderation#twitch_moderation_resolve_unban_requests)
* [twitch_moderation_get_blocked_terms](moderation#twitch_moderation_get_blocked_terms)
* [twitch_moderation_add_blocked_term](moderation#twitch_moderation_add_blocked_term)
* [twitch_moderation_remove_blocked_term](moderation#twitch_moderation_remove_blocked_term)
* [twitch_moderation_delete_chat_messages](moderation#twitch_moderation_delete_chat_messages)
* [twitch_moderation_get_moderated_channels](moderation#twitch_moderation_get_moderated_channels)
* [twitch_moderation_get_moderators](moderation#twitch_moderation_get_moderators)
* [twitch_moderation_add_channel_moderator](moderation#twitch_moderation_add_channel_moderator)
* [twitch_moderation_remove_channel_moderator](moderation#twitch_moderation_remove_channel_moderator)
* [twitch_moderation_get_vips](moderation#twitch_moderation_get_vips)
* [twitch_moderation_add_channel_vip](moderation#twitch_moderation_add_channel_vip)
* [twitch_moderation_remove_channel_vip](moderation#twitch_moderation_remove_channel_vip)
* [twitch_moderation_update_shield_mode_status](moderation#twitch_moderation_update_shield_mode_status)
* [twitch_moderation_get_shield_mode_status](moderation#twitch_moderation_get_shield_mode_status)
* [twitch_moderation_warn_chat_user](moderation#twitch_moderation_warn_chat_user)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_check_automod_status

**Twitch Endpoint:** [Check AutoMod Status](https://dev.twitch.tv/docs/api/reference/#check-automod-status)

This function checks whether AutoMod would flag the specified message for review.

AutoMod is a moderation tool that holds inappropriate or harassing chat messages for moderators to review. Moderators approve or deny the messages that AutoMod flags; only approved messages are released to chat. AutoMod detects misspellings and evasive language automatically. For information about AutoMod, see [How to Use AutoMod](https://help.twitch.tv/s/article/how-to-use-automod).

**Rate Limits**: Rates are limited per channel based on the account type rather than per access token.

|Account Type|Limit per minute|Limit per hour|
|------------|----------------|--------------|
|Normal      |5               |50            |
|Affiliate   |10              |100           |
|Partner     |30              |300           |

The above limits are in addition to the standard [Twitch API rate limits](https://dev.twitch.tv/docs/api/guide#twitch-rate-limits). The rate limit headers in the response represent the Twitch rate limits and not the above limits.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATION_READ`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_check_automod_status(broadcaster_id, data, msg_id, msg_text, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose AutoMod settings and list of blocked terms are used to check the message. This ID must match the user ID in the access token.|
|data|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The list of messages to check. The list must contain at least one message and may contain up to a maximum of 100 messages.|
|msg_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A caller-defined ID used to correlate this message with the same message in the response.|
|msg_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The message to check.|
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

These members are returned in the success callback:

| Member | Type | Description |
| -------| -----| ------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of messages and whether Twitch would approve them for chat.  |
| &nbsp;├──&nbsp;msg_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The caller-defined ID passed in the request.  |
| &nbsp;└──&nbsp;is_permitted | [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | A Boolean value that indicates whether Twitch would approve the message for chat or hold it for moderator review or block it from chat. Is `true` if Twitch would approve the message; otherwise, `false` if Twitch would hold the message for moderator review or block it from chat.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_manage_held_automod_messages

**Twitch Endpoint:** [Manage Held AutoMod Messages](https://dev.twitch.tv/docs/api/reference/#manage-held-automod-messages)

This function allows or denies the message that AutoMod flagged for review. For information about AutoMod, see [How to Use AutoMod](https://help.twitch.tv/s/article/how-to-use-automod).

To get messages that AutoMod is holding for review, subscribe to the **automod-queue.<moderator_id>.<channel_id>** [topic](https://dev.twitch.tv/docs/pubsub#topics) using [PubSub](https://dev.twitch.tv/docs/pubsub). PubSub sends a notification to your app when AutoMod holds a message for review.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATOR_MANAGE_AUTOMOD`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_manage_held_automod_messages(user_id, msg_id, action, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The moderator who is approving or denying the held message. This ID must match the user ID in the access token.|
|msg_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the message to allow or deny.|
|action|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The action to take for the message. Possible values are: `"ALLOW"`, `"DENY"`|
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

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_get_automod_settings

**Twitch Endpoint:** [Get AutoMod Settings](https://dev.twitch.tv/docs/api/reference/#get-automod-settings)

This function gets the broadcaster's AutoMod settings. The settings are used to automatically block inappropriate or harassing messages from appearing in the broadcaster's chat room.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATOR_READ_AUTOMOD_SETTINGS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_get_automod_settings(broadcaster_id, moderator_id, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose AutoMod settings you want to get.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's chat room. This ID must match the user ID in the user access token.|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of AutoMod settings. The list contains a single struct that contains all the AutoMod settings.  |
| &nbsp;├──&nbsp;broadcaster_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster's ID.  |
| &nbsp;├──&nbsp;moderator_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's ID.  |
| &nbsp;├──&nbsp;overall_level | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The default AutoMod level for the broadcaster. This field is `undefined` if the broadcaster has set one or more of the individual settings.  |
| &nbsp;├──&nbsp;disability | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for discrimination against disability.  |
| &nbsp;├──&nbsp;aggression | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for hostility involving aggression.  |
| &nbsp;├──&nbsp;sexuality_sex_or_gender | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The AutoMod level for discrimination based on sexuality, sex, or gender.  |
| &nbsp;├──&nbsp;misogyny | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for discrimination against women.  |
| &nbsp;├──&nbsp;bullying | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for hostility involving name calling or insults.  |
| &nbsp;├──&nbsp;swearing | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for profanity.  |
| &nbsp;├──&nbsp;race_ethnicity_or_religion | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for racial discrimination.  |
| &nbsp;└──&nbsp;sex_based_terms | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for sexual content.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_update_automod_settings

**Twitch Endpoint:** [Update AutoMod Settings](https://dev.twitch.tv/docs/api/reference/#update-automod-settings)

This function updates the broadcaster's AutoMod settings. The settings are used to automatically block inappropriate or harassing messages from appearing in the broadcaster's chat room.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATOR_MANAGE_AUTOMOD_SETTINGS`.

You must include all the fields that you want set after the operation completes. Typically, you'll call [twitch_moderation_get_automod_settings](moderation#twitch_moderation_get_automod_settings), update the fields you want to change in the sturct, and then pass the struct to this function.

You may set either `overall_level` or the individual settings like `aggression`, but not both.

Setting `overall_level` applies default values to the individual settings. However, setting `overall_level` to 4 does not necessarily mean that it applies 4 to all the individual settings. Instead, it applies a set of recommended defaults to the rest of the settings. For example, if you set `overall_level` to 2, Twitch provides some filtering on discrimination and sexual content, but more filtering on hostility.

If `overall_level` is currently set and you update `swearing` to 3, `overall_level` will be set to `undefined` and all settings other than `swearing` will be set to 0. The same is true if individual settings are set and you update `overall_level` to 3 — all the individual settings are updated to reflect the default level.

Note that if you set all the individual settings to values that match what `overall_level` would have set them to, Twitch changes AutoMod to use the default AutoMod level instead of using the individual settings.

Valid values for all levels are from 0 (no filtering) through 4 (most aggressive filtering). These levels affect how aggressively AutoMod holds back messages for moderators to review before they appear in chat or are denied (not shown).

| Field | Type | Description |
| ----- | ---- | ----------- |
| aggression | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for hostility involving aggression.  |
| bullying | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for hostility involving name calling or insults.  |
| disability | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for discrimination against disability.  |
| misogyny | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for discrimination against women.  |
| overall_level | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The default AutoMod level for the broadcaster.  |
| race_ethnicity_or_religion | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for racial discrimination.  |
| sex_based_terms | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for sexual content.  |
| sexuality_sex_or_gender | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The AutoMod level for discrimination based on sexuality, sex, or gender.  |
| swearing | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for profanity.  |

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_update_automod_settings(broadcaster_id, moderator_id, settings, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose AutoMod settings you want to update.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's chat room. This ID must match the user ID in the user access token.|
|settings|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's chat room. This ID must match the user ID in the user access token.|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of AutoMod settings. The list contains a single struct that contains all the AutoMod settings.  |
| &nbsp;├──&nbsp;broadcaster_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster's ID.  |
| &nbsp;├──&nbsp;moderator_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's ID.  |
| &nbsp;├──&nbsp;overall_level | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The default AutoMod level for the broadcaster. This field is `undefined` if the broadcaster has set one or more of the individual settings.  |
| &nbsp;├──&nbsp;disability | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for discrimination against disability.  |
| &nbsp;├──&nbsp;aggression | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for hostility involving aggression.  |
| &nbsp;├──&nbsp;sexuality_sex_or_gender | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The AutoMod level for discrimination based on sexuality, sex, or gender.  |
| &nbsp;├──&nbsp;misogyny | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for discrimination against women.  |
| &nbsp;├──&nbsp;bullying | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for hostility involving name calling or insults.  |
| &nbsp;├──&nbsp;swearing | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for profanity.  |
| &nbsp;├──&nbsp;race_ethnicity_or_religion | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for racial discrimination.  |
| &nbsp;└──&nbsp;sex_based_terms | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The Automod level for sexual content.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_get_banned_users

**Twitch Endpoint:** [Get Banned Users](https://dev.twitch.tv/docs/api/reference/#get-banned-users)

This function gets all users that the broadcaster banned or put in a timeout.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the `TWITCH_SCOPE_MODERATION_READ` or `TWITCH_SCOPE_MODERATOR_MANAGE_BANNED_USERS` scope.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_get_banned_users(broadcaster_id, optionals, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose list of banned users you want to get. This ID must match the user ID in the access token.|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- `user_id` : [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) : A list of user IDs used to filter the results. To specify more than one ID, pass an array with the ID of each user you want to get. You may specify a maximum of 100 IDs. The returned list includes only those users that were banned or put in a timeout. The list is returned in the same order that you specified the IDs.<br>- `first` : [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) : The maximum number of items to return per page in the response. The minimum page size is 1 item per page and the maximum is 100 items per page. The default is 20.<br>- `after` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The cursor used to get the next page of results. The **Pagination** struct in the response contains the cursor's value. [Read more](https://dev.twitch.tv/docs/api/guide#pagination)<br>- `before` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The cursor used to get the previous page of results. The **Pagination** struct in the response contains the cursor's value. [Read more](https://dev.twitch.tv/docs/api/guide#pagination)|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of users that were banned or put in a timeout.  |
| &nbsp;├──&nbsp;user_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The ID of the banned user.  |
| &nbsp;├──&nbsp;user_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The banned user's login name.  |
| &nbsp;├──&nbsp;user_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The banned user's display name.  |
| &nbsp;├──&nbsp;expires_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) of when the timeout expires, or an empty string if the user is permanently banned.  |
| &nbsp;├──&nbsp;created_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) of when the user was banned.  |
| &nbsp;├──&nbsp;reason | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The reason the user was banned or put in a timeout if the moderator provided one.  |
| &nbsp;├──&nbsp;moderator_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The ID of the moderator that banned the user or put them in a timeout.  |
| &nbsp;├──&nbsp;moderator_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's login name.  |
| &nbsp;└──&nbsp;moderator_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's display name.  |
| pagination | [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)  | Contains the information used to page through the list of results. The struct is empty if there are no more pages left to page through. [Read More](https://dev.twitch.tv/docs/api/guide#pagination)  |
| &nbsp;└──&nbsp;cursor | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The cursor used to get the next page of results. Use the cursor to set the request's `after` parameter.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_ban_user

**Twitch Endpoint:** [Ban User](https://dev.twitch.tv/docs/api/reference/#ban-user)

This function bans a user from participating in the specified broadcaster's chat room or puts them in a timeout.

For information about banning or putting users in a timeout, see [Ban a User](https://help.twitch.tv/s/article/how-to-manage-harassment-in-chat#TheBanFeature) and [Timeout a User](https://help.twitch.tv/s/article/how-to-manage-harassment-in-chat#TheTimeoutFeature).

If the user is currently in a timeout, you can call this endpoint to change the duration of the timeout or ban them altogether. If the user is currently banned, you cannot call this method to put them in a timeout instead.

To remove a ban or end a timeout, see [Unban user](https://dev.twitch.tv/docs/api/reference/#unban-user).

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATOR_MANAGE_BANNED_USERS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_ban_user(broadcaster_id, moderator_id, data, user_id, optionals, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose chat room the user is being banned from.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's chat room. This ID must match the user ID in the user access token.|
|data|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|Identifies the user and type of ban.|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the user to ban or put in a timeout.|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- `duration` : [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) : To ban a user indefinitely, don't include this field. To put a user in a timeout, include this field and specify the timeout period, in seconds. The minimum timeout is 1 second and the maximum is 1,209,600 seconds (2 weeks). To end a user's timeout early, set this field to 1, or use the [twitch_moderation_unban_user](moderation#twitch_moderation_unban_user) endpoint.<br>- `reason` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The reason the you're banning the user or putting them in a timeout. The text is user defined and is limited to a maximum of 500 characters.|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | A list that contains the user you successfully banned or put in a timeout.  |
| &nbsp;├──&nbsp;broadcaster_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster whose chat room the user was banned from chatting in.  |
| &nbsp;├──&nbsp;moderator_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator that banned or put the user in the timeout.  |
| &nbsp;├──&nbsp;user_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The user that was banned or put in a timeout.  |
| &nbsp;├──&nbsp;created_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) that the ban or timeout was placed.  |
| &nbsp;└──&nbsp;end_time | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) that the timeout will end. Is `undefined` if the user was banned instead of being put in a timeout.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_unban_user

**Twitch Endpoint:** [Unban User](https://dev.twitch.tv/docs/api/reference/#unban-user)

This function removes the ban or timeout that was placed on the specified user.

To ban a user, see [twitch_moderation_ban_user](moderation#twitch_moderation_ban_user).

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATOR_MANAGE_BANNED_USERS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_unban_user(broadcaster_id, moderator_id, user_id, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose chat room the user is banned from chatting in.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's chat room. This ID must match the user ID in the user access token.|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the user to remove the ban or timeout from.|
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

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_get_unban_requests

**Twitch Endpoint:** [Get Unban Requests](https://dev.twitch.tv/docs/api/reference/#get-unban-requests)

This function gets a list of unban requests for a broadcaster's channel.

* Requires a user access token that includes the `TWITCH_SCOPE_MODERATOR_READ_UNBAN_REQUESTS` or `TWITCH_SCOPE_MODERATOR_MANAGE_UNBAN_REQUESTS` scope.
* Parameter `moderator_id` must match the `user_id` in the [User-Access token](https://dev.twitch.tv/docs/authentication#user-access-tokens)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_get_unban_requests(broadcaster_id, moderator_id, status, optionals, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose channel is receiving unban requests.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's unban requests. This ID must match the user ID in the user access token.|
|status|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Filter by a status: `"pending"`, `"approved"`, `"denied"`, `"acknowledged"`, `"canceled"`|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- `user_id` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The ID used to filter what unban requests are returned.<br>- `after` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : Cursor used to get next page of results. Pagination struct in response contains cursor value.<br>- `first` : [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) : The maximum number of items to return per page in response|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | A list that contains information about the channel's unban requests.  |
| &nbsp;├──&nbsp;id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Unban request ID.  |
| &nbsp;├──&nbsp;broadcaster_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | User ID of broadcaster whose channel is receiving the unban request.  |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──&nbsp;broadcaster_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster's display name.  |
| &nbsp;├──&nbsp;broadcaster_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster's login name.  |
| &nbsp;├──&nbsp;moderator_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | User ID of moderator who approved/denied the request.  |
| &nbsp;├──&nbsp;moderator_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's login name.  |
| &nbsp;├──&nbsp;moderator_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's display name.  |
| &nbsp;├──&nbsp;user_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | User ID of the requestor who is asking for an unban.  |
| &nbsp;├──&nbsp;user_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The user's login name.  |
| &nbsp;├──&nbsp;user_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The user's display name.  |
| &nbsp;├──&nbsp;text | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Text of the request from the requesting user.  |
| &nbsp;├──&nbsp;status | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Status of the request. One of: `"pending"`, `"approved"`, `"denied"`, `"acknowledged"`, `"canceled"`  |
| &nbsp;├──&nbsp;created_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Timestamp of when the unban request was created.  |
| &nbsp;├──&nbsp;resolved_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Timestamp of when moderator/broadcaster approved or denied the request.  |
| &nbsp;└──&nbsp;resolution_text | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Text input by the resolver (moderator) of the unban request.  |
| pagination | [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)  | Contains information used to page through a list of results. The struct is empty if there are no more pages left to page through.  |
| &nbsp;└──&nbsp;cursor | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The cursor used to get the next page of results. Use the cursor to set the request's `after` parameter.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_resolve_unban_requests

**Twitch Endpoint:** [Resolve Unban Requests](https://dev.twitch.tv/docs/api/reference/#resolve-unban-requests)

This function resolves an unban request by approving or denying it.

* Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATOR_MANAGE_UNBAN_REQUESTS`.
* Parameter `moderator_id` must match the `user_id` in the [User-Access token](https://dev.twitch.tv/docs/authentication#user-access-tokens).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_resolve_unban_requests(broadcaster_id, moderator_id, unban_request_id, status, optionals, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose channel is approving or denying the unban request.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's unban requests. This ID must match the user ID in the user access token.|
|unban_request_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's unban requests. This ID must match the user ID in the user access token.|
|status|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Resolution status: `"approved"`, `"denied"`|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- `resolution_text` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : Message supplied by the unban request resolver. The message is limited to a maximum of 500 characters.|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  |   |
| &nbsp;├──&nbsp;id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Unban request ID.  |
| &nbsp;├──&nbsp;broadcaster_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | User ID of broadcaster whose channel is receiving the unban request.  |
| &nbsp;├──&nbsp;broadcaster_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster's login name.  |
| &nbsp;├──&nbsp;broadcaster_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster's display name.  |
| &nbsp;├──&nbsp;moderator_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | User ID of moderator who approved/denied the request.  |
| &nbsp;├──&nbsp;moderator_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's login name.  |
| &nbsp;├──&nbsp;moderator_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's display name.  |
| &nbsp;├──&nbsp;user_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | User ID of the requestor who is asking for an unban.  |
| &nbsp;├──&nbsp;user_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The user's login name.  |
| &nbsp;├──&nbsp;user_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The user's display name.  |
| &nbsp;├──&nbsp;text | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Text of the request from the requesting user.  |
| &nbsp;├──&nbsp;status | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Status of the request. One of: `"approved"`, `"denied"`  |
| &nbsp;├──&nbsp;created_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Timestamp of when the unban request was created.  |
| &nbsp;├──&nbsp;resolved_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Timestamp of when moderator/broadcaster approved or denied the request.  |
| &nbsp;└──&nbsp;resolution_text | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Text input by the resolver (moderator) of the unban request.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_get_blocked_terms

**Twitch Endpoint:** [Get Blocked Terms](https://dev.twitch.tv/docs/api/reference/#get-blocked-terms)

This function gets the broadcaster's list of non-private, blocked words or phrases. These are the terms that the broadcaster or moderator added manually or that were denied by AutoMod.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the `TWITCH_SCOPE_MODERATOR_READ_BLOCKED_TERMS` or `TWITCH_SCOPE_MODERATOR_MANAGE_BLOCKED_TERMS` scope.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_get_blocked_terms(broadcaster_id, moderator_id, optionals, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose blocked terms you're getting.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's chat room. This ID must match the user ID in the user access token.|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- `first` : [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) : The maximum number of items to return per page in the response. The minimum page size is 1 item per page and the maximum is 100 items per page. The default is 20.<br>- `after` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The cursor used to get the next page of results. The **Pagination** struct in the response contains the cursor's value.|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of blocked terms. The list is in descending order of when they were created (see the `created_at` timestamp).  |
| &nbsp;├──&nbsp;broadcaster_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster that owns the list of blocked terms.  |
| &nbsp;├──&nbsp;moderator_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator that blocked the word or phrase from being used in the broadcaster's chat room.  |
| &nbsp;├──&nbsp;id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | An ID that identifies this blocked term.  |
| &nbsp;├──&nbsp;text | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The blocked word or phrase.  |
| &nbsp;├──&nbsp;created_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) that the term was blocked.  |
| &nbsp;├──&nbsp;updated_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) that the term was updated. When the term is added, this timestamp is the same as `created_at`. The timestamp changes as AutoMod continues to deny the term.  |
| &nbsp;└──&nbsp;expires_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) that the blocked term is set to expire. After the block expires, users may use the term in the broadcaster's chat room.This field is `undefined` if the term was added manually or was permanently blocked by AutoMod.  |
| pagination | [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)  | Contains the information used to page through the list of results. The struct is empty if there are no more pages left to page through. [Read More](https://dev.twitch.tv/docs/api/guide#pagination)  |
| &nbsp;└──&nbsp;cursor | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The cursor used to get the next page of results. Use the cursor to set the request's `after` parameter.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_add_blocked_term

**Twitch Endpoint:** [Add Blocked Term](https://dev.twitch.tv/docs/api/reference/#add-blocked-term)

This function adds a word or phrase to the broadcaster's list of blocked terms. These are the terms that the broadcaster doesn't want used in their chat room.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATOR_MANAGE_BLOCKED_TERMS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_add_blocked_term(broadcaster_id, moderator_id, text, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster that owns the list of blocked terms.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's chat room. This ID must match the user ID in the user access token.|
|text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The word or phrase to block from being used in the broadcaster's chat room. The term must contain a minimum of 2 characters and may contain up to a maximum of 500 characters.Terms may include a wildcard character (*). The wildcard character must appear at the beginning or end of a word or set of characters. For example, *foo or foo*.If the blocked term already exists, the response contains the existing blocked term.|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | A list that contains the single blocked term that the broadcaster added.  |
| &nbsp;├──&nbsp;broadcaster_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster that owns the list of blocked terms.  |
| &nbsp;├──&nbsp;moderator_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator that blocked the word or phrase from being used in the broadcaster's chat room.  |
| &nbsp;├──&nbsp;id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | An ID that identifies this blocked term.  |
| &nbsp;├──&nbsp;text | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The blocked word or phrase.  |
| &nbsp;├──&nbsp;created_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) that the term was blocked.  |
| &nbsp;├──&nbsp;updated_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) that the term was updated. When the term is added, this timestamp is the same as `created_at`. The timestamp changes as AutoMod continues to deny the term.  |
| &nbsp;└──&nbsp;expires_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) that the blocked term is set to expire. After the block expires, users may use the term in the broadcaster's chat room.This field is `undefined` if the term was added manually or was permanently blocked by AutoMod.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_remove_blocked_term

**Twitch Endpoint:** [Remove Blocked Term](https://dev.twitch.tv/docs/api/reference/#remove-blocked-term)

This function removes the word or phrase from the broadcaster's list of blocked terms.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATOR_MANAGE_BLOCKED_TERMS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_remove_blocked_term(broadcaster_id, moderator_id, id, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster that owns the list of blocked terms.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's chat room. This ID must match the user ID in the user access token.|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the blocked term to remove from the broadcaster's list of blocked terms.|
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

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_delete_chat_messages

**Twitch Endpoint:** [func_name](https://dev.twitch.tv/docs/api/reference/#delete-chat-messages)

This function removes a single chat message or all chat messages from the broadcaster's chat room.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATOR_MANAGE_CHAT_MESSAGES`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_delete_chat_messages(broadcaster_id, moderator_id, optionals, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster that owns the chat room to remove messages from.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that has permission to moderate the broadcaster's chat room. This ID must match the user ID in the user access token.|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- `message_id` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The ID of the message to remove. The `id` tag in the [PRIVMSG](https://dev.twitch.tv/docs/irc/tags#privmsg-tags) tag contains the message's ID. Restrictions: The message must have been created within the last 6 hours. The message must not belong to the broadcaster. The message must not belong to another moderator. If not specified, the request removes all messages in the broadcaster's chat room.|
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

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_get_moderated_channels

**Twitch Endpoint:** [Get Moderated Channels](https://dev.twitch.tv/docs/api/reference/#get-moderated-channels)

This function gets a list of channels that the specified user has moderator privileges in.

* Parameter `user_id` must match the user ID in the [User-Access Token](https://dev.twitch.tv/docs/authentication#user-access-tokens)
* Requires [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_USER_READ_MODERATED_CHANNELS`

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_get_moderated_channels(user_id, optionals, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A user's ID. Returns the list of channels that this user has moderator privileges in. This ID must match the user ID in the user OAuth token|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- `after` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The cursor used to get the next page of results. The Pagination struct in the response contains the cursor's value.<br>- `first` : [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) : The maximum number of items to return per page in the response. Minimum page size is 1 item per page and the maximum is 100. The default is 20.|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of channels that the user has moderator privileges in.  |
| &nbsp;├──&nbsp;broadcaster_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | An ID that uniquely identifies the channel this user can moderate.  |
| &nbsp;├──&nbsp;broadcaster_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The channel's login name.  |
| &nbsp;└──&nbsp;broadcaster_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The channels' display name.  |
| pagination | [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)  | Contains the information used to page through the list of results. The struct is empty if there are no more pages left to page through.  |
| &nbsp;└──&nbsp;cursor | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The cursor used to get the next page of results. Use the cursor to set the request's `after` parameter.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_get_moderators

**Twitch Endpoint:** [Get Moderators](https://dev.twitch.tv/docs/api/reference/#get-moderators)

This function gets all users allowed to moderate the broadcaster's chat room.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATION_READ`. If your app also adds and removes moderators, you can use the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_CHANNEL_MANAGE_MODERATORS`.instead.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_get_moderators(broadcaster_id, optionals, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose list of moderators you want to get. This ID must match the user ID in the access token.|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- `user_id` : [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) : A list of user IDs used to filter the results. To specify more than one ID, pass an array with the user ID of each moderator you want to get. You may specify a maximum of 100 IDs. The returned list includes only the users from the list who are moderators in the broadcaster's channel. The list is returned in the same order as you specified the IDs.<br>- `first` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The maximum number of items to return per page in the response. The minimum page size is 1 item per page and the maximum is 100 items per page. The default is 20.<br>- `after` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The cursor used to get the next page of results. The **Pagination** struct in the response contains the cursor's value. [Read more](https://dev.twitch.tv/docs/api/guide#pagination)|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of moderators.  |
| &nbsp;├──&nbsp;user_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The ID of the user that has permission to moderate the broadcaster's channel.  |
| &nbsp;├──&nbsp;user_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The user's login name.  |
| &nbsp;└──&nbsp;user_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The user's display name.  |
| pagination | [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)  | Contains the information used to page through the list of results. The struct is empty if there are no more pages left to page through. [Read More](https://dev.twitch.tv/docs/api/guide#pagination)  |
| &nbsp;└──&nbsp;cursor | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The cursor used to get the next page of results. Use the cursor to set the request's `after` parameter.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_add_channel_moderator

**Twitch Endpoint:** [Add Channel Moderator](https://dev.twitch.tv/docs/api/reference/#add-channel-moderator)

This function adds a moderator to the broadcaster's chat room.

**Rate Limits**: The broadcaster may add a maximum of 10 moderators within a 10-second window.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_CHANNEL_MANAGE_MODERATORS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_add_channel_moderator(broadcaster_id, user_id, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster that owns the chat room. This ID must match the user ID in the access token.|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the user to add as a moderator in the broadcaster's chat room.|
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

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_remove_channel_moderator

**Twitch Endpoint:** [Remove Channel Moderator](https://dev.twitch.tv/docs/api/reference/#remove-channel-moderator)

This function removes a moderator from the broadcaster's chat room.

**Rate Limits**: The broadcaster may remove a maximum of 10 moderators within a 10-second window.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_CHANNEL_MANAGE_MODERATORS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_remove_channel_moderator(broadcaster_id, user_id, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster that owns the chat room. This ID must match the user ID in the access token.|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the user to remove as a moderator from the broadcaster's chat room.|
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

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_get_vips

**Twitch Endpoint:** [Get VIPs](https://dev.twitch.tv/docs/api/reference/#get-vips)

This function gets a list of the broadcaster's VIPs.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_CHANNEL_READ_VIPS`. If your app also adds and removes VIP status, you can use the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_CHANNEL_MANAGE_VIPS`.instead.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_get_vips(broadcaster_id, optionals, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose list of VIPs you want to get. This ID must match the user ID in the access token.|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- `user_id` : [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) : Filters the list for specific VIPs. To specify more than one user, pass an array with the ID of each user to get. The maximum number of IDs that you may specify is 100. Ignores the ID of those users in the list that aren't VIPs.<br>- `first` : [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) : The maximum number of items to return per page in the response. The minimum page size is 1 item per page and the maximum is 100. The default is 20.<br>- `after` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The cursor used to get the next page of results. The **Pagination** struct in the response contains the cursor's value. [Read More](https://dev.twitch.tv/docs/api/guide#pagination)|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of VIPs. The list is empty if the broadcaster doesn't have VIP users.  |
| &nbsp;├──&nbsp;user_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | An ID that uniquely identifies the VIP user.  |
| &nbsp;├──&nbsp;user_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The user's display name.  |
| &nbsp;└──&nbsp;user_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The user's login name.  |
| pagination | [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)  | Contains the information used to page through the list of results. The struct is empty if there are no more pages left to page through. [Read More](https://dev.twitch.tv/docs/api/guide#pagination)  |
| &nbsp;└──&nbsp;cursor | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The cursor used to get the next page of results. Use the cursor to set the request's `after` parameter.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_add_channel_vip

**Twitch Endpoint:** [Add Channel VIP](https://dev.twitch.tv/docs/api/reference/#add-channel-vip)

This function adds the specified user as a VIP in the broadcaster's channel.

**Rate Limits**: The broadcaster may add a maximum of 10 VIPs within a 10-second window.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_CHANNEL_MANAGE_VIPS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_add_channel_vip(user_id, broadcaster_id, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the user to give VIP status to.|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster that's adding the user as a VIP. This ID must match the user ID in the access token.|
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

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_remove_channel_vip

**Twitch Endpoint:** [Remove Channel VIP](https://dev.twitch.tv/docs/api/reference/#remove-channel-vip)

This function removes the specified user as a VIP in the broadcaster's channel.

If the broadcaster is removing the user's VIP status, the ID in the `broadcaster_id` parameter must match the user ID in the access token; otherwise, if the user is removing their VIP status themselves, the ID in the `user_id` parameter must match the user ID in the access token.

Rate Limits: The broadcaster may remove a maximum of 10 VIPs within a 10-second window.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_CHANNEL_MANAGE_VIPS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_remove_channel_vip(user_id, broadcaster_id, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the user to remove VIP status from.|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster who owns the channel where the user has VIP status.|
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

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_update_shield_mode_status

**Twitch Endpoint:** [Update Shield Mode Status](https://dev.twitch.tv/docs/api/reference/#update-shield-mode-status)

This function activates or deactivates the broadcaster's Shield Mode.

Twitch's Shield Mode feature is like a panic button that broadcasters can push to protect themselves from chat abuse coming from one or more accounts. When activated, Shield Mode applies the overrides that the broadcaster configured in the Twitch UX. If the broadcaster hasn't configured Shield Mode, it applies default overrides.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATOR_MANAGE_SHIELD_MODE`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_update_shield_mode_status(broadcaster_id, moderator_id, is_active, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose Shield Mode you want to activate or deactivate.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that is one of the broadcaster's moderators. This ID must match the user ID in the access token.|
|is_active|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A Boolean value that determines whether to activate Shield Mode. Set to `true` to activate Shield Mode; otherwise, `false` to deactivate Shield Mode.|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | A list that contains a single struct with the broadcaster's updated Shield Mode status.  |
| &nbsp;├──&nbsp;is_active | [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | A Boolean value that determines whether Shield Mode is active. Is `true` if Shield Mode is active; otherwise, `false`.  |
| &nbsp;├──&nbsp;moderator_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | An ID that identifies the moderator that last activated Shield Mode.  |
| &nbsp;├──&nbsp;moderator_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's login name.  |
| &nbsp;├──&nbsp;moderator_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's display name.  |
| &nbsp;└──&nbsp;last_activated_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC timestamp (in RFC3339 format) of when Shield Mode was last activated.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_get_shield_mode_status

**Twitch Endpoint:** [Get Shield Mode Status](https://dev.twitch.tv/docs/api/reference/#get-shield-mode-status)

This function gets the broadcaster's Shield Mode activation status.

To receive notification when the broadcaster activates and deactivates Shield Mode, subscribe to the [channel.shield_mode.begin](https://dev.twitch.tv/docs/eventsub/eventsub-subscription-types#channelshield_modebegin) and [channel.shield_mode.end](https://dev.twitch.tv/docs/eventsub/eventsub-subscription-types#channelshield_modeend) subscription types.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the `TWITCH_SCOPE_MODERATOR_READ_SHIELD_MODE` or `TWITCH_SCOPE_MODERATOR_MANAGE_SHIELD_MODE` scope.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_get_shield_mode_status(broadcaster_id, moderator_id, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose Shield Mode activation status you want to get.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster or a user that is one of the broadcaster's moderators. This ID must match the user ID in the access token.|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | A list that contains a single struct with the broadcaster's Shield Mode status.  |
| &nbsp;├──&nbsp;is_active | [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | A Boolean value that determines whether Shield Mode is active. Is `true` if the broadcaster activated Shield Mode; otherwise, `false`.  |
| &nbsp;├──&nbsp;moderator_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | An ID that identifies the moderator that last activated Shield Mode. Is an empty string if Shield Mode hasn't been previously activated.  |
| &nbsp;├──&nbsp;moderator_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's login name. Is an empty string if Shield Mode hasn't been previously activated.  |
| &nbsp;├──&nbsp;moderator_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The moderator's display name. Is an empty string if Shield Mode hasn't been previously activated.  |
| &nbsp;└──&nbsp;last_activated_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC timestamp (in RFC3339 format) of when Shield Mode was last activated. Is an empty string if Shield Mode hasn't been previously activated.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_moderation_warn_chat_user

**Twitch Endpoint:** [Warn Chat User](https://dev.twitch.tv/docs/api/reference#warn-chat-user)

This function warns a user in the specified broadcaster's chat room, preventing them from chat interaction until the warning is acknowledged. New warnings can be issued to a user when they already have a warning in the channel (new warning will replace old warning).

> [!NOTE]
>
>  Requires a user access token that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_MODERATOR_MANAGE_WARNINGS`. Parameter `moderator_id` must match the `user_id` in the [user access token](https://dev.twitch.tv/docs/authentication/#user-access-tokens).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_moderation_warn_chat_user(broadcaster_id, moderator_id, data, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the channel in which the warning will take effect.|
|moderator_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the twitch user who requested the warning.|
|data|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|A list that contains information about the warning.<br><br>- `user_id` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The ID of the twitch user to be warned.<br>- `reason` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : A custom reason for the warning. **Max 500 chars**.|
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

These members are returned in the success callback:

| Member | Type | Description |
| -----------| ------------| ------------------------------|
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | An array that contains information about the warning. |
| broadcaster_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The ID of the channel in which the warning will take effect. |
| user_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The ID of the warned user. |
| moderator_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The ID of the user who applied the warning. |
| reason | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The reason provided for warning. |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>
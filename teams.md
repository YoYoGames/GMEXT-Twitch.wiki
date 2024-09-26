<a id="top"></a>

# **Teams**

## Functions

These are the functions of this module:

* [twitch_teams_get_channel_teams](teams#twitch_teams_get_channel_teams)
* [twitch_teams_get_teams](teams#twitch_teams_get_teams)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_teams_get_channel_teams

**Twitch Endpoint:** [Get Channel Teams](https://dev.twitch.tv/docs/api/reference/#get-channel-teams)

This function gets the list of Twitch teams that the broadcaster is a member of.

> [!NOTE]
>
>  Requires an [app access token](https://dev.twitch.tv/docs/authentication#app-access-tokens) or [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_teams_get_channel_teams(broadcaster_id, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|broadcaster_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the broadcaster whose teams you want to get.|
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
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of teams that the broadcaster is a member of. Returns an empty array if the broadcaster is not a member of a team.  |
| &nbsp;├──&nbsp;broadcaster_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | An ID that identifies the broadcaster.  |
| &nbsp;├──&nbsp;broadcaster_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster's login name.  |
| &nbsp;├──&nbsp;broadcaster_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster's display name.  |
| &nbsp;├──&nbsp;background_image_url | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | A URL to the team's background image.  |
| &nbsp;├──&nbsp;banner | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | A URL to the team's banner.  |
| &nbsp;├──&nbsp;created_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) of when the team was created.  |
| &nbsp;├──&nbsp;updated_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) of the last time the team was updated.  |
| &nbsp;├──&nbsp;info | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The team's description. The description may contain formatting such as Markdown, HTML, newline (\n) characters, etc.  |
| &nbsp;├──&nbsp;thumbnail_url | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | A URL to a thumbnail image of the team's logo.  |
| &nbsp;├──&nbsp;team_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The team's name.  |
| &nbsp;├──&nbsp;team_display_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The team's display name.  |
| &nbsp;└──&nbsp;id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | An ID that identifies the team.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_teams_get_teams

**Twitch Endpoint:** [Get Teams](https://dev.twitch.tv/docs/api/reference/#get-teams)

This function gets information about the specified Twitch team. [Read More](https://help.twitch.tv/s/article/twitch-teams)

> [!NOTE]
>
>  Requires an [app access token](https://dev.twitch.tv/docs/authentication#app-access-tokens) or [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_teams_get_teams(name, id, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the team to get. This parameter and the `id` parameter are mutually exclusive; you must specify the team's name or ID but not both.|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the team to get. This parameter and the `name` parameter are mutually exclusive; you must specify the team's name or ID but not both.|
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
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | A list that contains the single team that you requested.  |
| &nbsp;├──&nbsp;users | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of team members.  |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──&nbsp;user_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | An ID that identifies the team member.  |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──&nbsp;user_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The team member's login name.  |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──&nbsp;user_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The team member's display name.  |
| &nbsp;├──&nbsp;background_image_url | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | A URL to the team's background image.  |
| &nbsp;├──&nbsp;banner | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | A URL to the team's banner.  |
| &nbsp;├──&nbsp;created_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) of when the team was created.  |
| &nbsp;├──&nbsp;updated_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The UTC date and time (in RFC3339 format) of the last time the team was updated.  |
| &nbsp;├──&nbsp;info | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The team's description. The description may contain formatting such as Markdown, HTML, newline (\n) characters, etc.  |
| &nbsp;├──&nbsp;thumbnail_url | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | A URL to a thumbnail image of the team's logo.  |
| &nbsp;├──&nbsp;team_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The team's name.  |
| &nbsp;├──&nbsp;team_display_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The team's display name.  |
| &nbsp;└──&nbsp;id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | An ID that identifies the team.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>
<a id="top"></a>

# **Videos**

## Functions

These are the functions of this module:

* [twitch_videos_get_videos](videos#twitch_videos_get_videos)
* [twitch_videos_delete_videos](videos#twitch_videos_delete_videos)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_videos_get_videos

**Twitch Endpoint:** [Get Videos](https://dev.twitch.tv/docs/api/reference/#get-videos)

This function gets information about one or more published videos. You may get videos by ID, by user, or by game/category.

You may apply several filters to get a subset of the videos. The filters are applied as an AND operation to each video. For example, if `language` is set to `"de"` and `game_id` is set to `"21779"`, the response includes only videos that show playing League of Legends by users that stream in German. The filters apply only if you get videos by user ID or game ID.

> [!NOTE]
>
>  Requires an [app access token](https://dev.twitch.tv/docs/authentication#app-access-tokens) or [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_videos_get_videos(id, user_id, game_id, optionals, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A list of IDs that identify the videos you want to get. To get more than one video, include this parameter for each video you want to get. For example, `id=1234&amp;id=5678`. You may specify a maximum of 100 IDs. The endpoint ignores duplicate IDs and IDs that weren't found (if there's at least one valid ID).The `id`, `user_id`, and `game_id` parameters are mutually exclusive.|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the user whose list of videos you want to get. The `id`, `user_id`, and `game_id` parameters are mutually exclusive.|
|game_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A category or game ID. The response contains a maximum of 500 videos that show this content. To get category/game IDs, use the [twitch_search_categories](search#twitch_search_categories) function.The `id`, `user_id`, and `game_id` parameters are mutually exclusive.|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- `language` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : A filter used to filter the list of videos by the language that the video owner broadcasts in. For example, to get videos that were broadcast in German, set this parameter to the ISO 639-1 two-letter code for German (i.e., `DE`). For a list of supported languages, see [Supported Stream Language](https://help.twitch.tv/s/article/languages-on-twitch?language=en_US#streamlang). If the language is not supported, use `"other"`. Specify this parameter only if you specify the `game_id` parameter.<br>- `period` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : A filter used to filter the list of videos by when they were published. For example, videos published in the last week. Possible values are: `"all"`, `"day"`, `"month"`, `"week"`. The default is `"all"`, which returns videos published in all periods. Specify this parameter only if you specify the `game_id` or `user_id` parameter.<br>- `sort` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The order to sort the returned videos in. Possible values are: `"time"` — Sort the results in descending order by when they were created (i.e., latest video first),  `"trending"` — Sort the results in descending order by biggest gains in viewership (i.e., highest trending video first), `"views"` — Sort the results in descending order by most views (i.e., highest number of views first). The default is `"time"`. Specify this parameter only if you specify the `game_id` or `user_id` parameter.<br>- `type` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : A filter used to filter the list of videos by the video's type. Possible case-sensitive values are: `"all"`, `"archive"` — On-demand videos (VODs) of past streams, `"highlight"` — Highlight reels of past streams, `"upload"` — External videos that the broadcaster uploaded using the Video Producer. The default is `"all"`, which returns all video types. Specify this parameter only if you specify the `game_id` or `user_id` parameter.<br>- `first` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The maximum number of items to return per page in the response. The minimum page size is 1 item per page and the maximum is 100. The default is 20. Specify this parameter only if you specify the `game_id` or `user_id` parameter.<br>- `after` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The cursor used to get the next page of results. The **Pagination** struct in the response contains the cursor's value. [Read more](https://dev.twitch.tv/docs/api/guide#pagination). Specify this parameter only if you specify the `user_id` parameter.<br>- `before` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The cursor used to get the previous page of results. The **Pagination** struct in the response contains the cursor's value. [Read more](https://dev.twitch.tv/docs/api/guide#pagination). Specify this parameter only if you specify the `user_id` parameter.|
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
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of published videos that match the filter criteria.  |
| &nbsp;├──&nbsp;id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | An ID that identifies the video.  |
| &nbsp;├──&nbsp;stream_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The ID of the stream that the video originated from if the video's type is `"archive"`; otherwise, `undefined`.  |
| &nbsp;├──&nbsp;user_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The ID of the broadcaster that owns the video.  |
| &nbsp;├──&nbsp;user_login | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster's login name.  |
| &nbsp;├──&nbsp;user_name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The broadcaster's display name.  |
| &nbsp;├──&nbsp;title | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The video's title.  |
| &nbsp;├──&nbsp;description | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The video's description.  |
| &nbsp;├──&nbsp;created_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The date and time, in UTC, of when the video was created. The timestamp is in RFC3339 format.  |
| &nbsp;├──&nbsp;published_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The date and time, in UTC, of when the video was published. The timestamp is in RFC3339 format.  |
| &nbsp;├──&nbsp;url | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The video's URL.  |
| &nbsp;├──&nbsp;thumbnail_url | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | A URL to a thumbnail image of the video. Before using the URL, you must replace the `%{width}` and `%{height}` placeholders with the width and height of the thumbnail you want returned. Due to current limitations, `${width}` must be 320 and `${height}` must be 180.  |
| &nbsp;├──&nbsp;viewable | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The video's viewable state. Always set to `"public"`.  |
| &nbsp;├──&nbsp;view_count | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The number of times that users have watched the video.  |
| &nbsp;├──&nbsp;language | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The ISO 639-1 two-letter language code that the video was broadcast in. For example, the language code is `"DE"` if the video was broadcast in German. For a list of supported languages, see [Supported Stream Language](https://help.twitch.tv/s/article/languages-on-twitch#streamlang). The language value is `"other"` if the video was broadcast in a language not in the list of supported languages.  |
| &nbsp;├──&nbsp;type | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The video's type. Possible values are: `"archive"` — An on-demand video (VOD) of one of the broadcaster's past streams, `"highlight"` — A highlight reel of one of the broadcaster's past streams. See [Creating Highlights](https://help.twitch.tv/s/article/creating-highlights-and-stream-markers), `"upload"` — A video that the broadcaster uploaded to their video library. See Upload under [Video Producer](https://help.twitch.tv/s/article/video-on-demand?language=en_US#videoproducer).  |
| &nbsp;├──&nbsp;duration | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The video's length in ISO 8601 duration format. For example, 3m21s represents 3 minutes, 21 seconds.  |
| &nbsp;└──&nbsp;muted_segments | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The segments that Twitch Audio Recognition muted; otherwise, `undefined`.  |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──&nbsp;duration | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The duration of the muted segment, in seconds.  |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──&nbsp;offset | [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)  | The offset, in seconds, from the beginning of the video to where the muted segment begins.  |
| pagination | [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)  | Contains the information used to page through the list of results. The struct is empty if there are no more pages left to page through. [Read More](https://dev.twitch.tv/docs/api/guide#pagination)  |
| &nbsp;└──&nbsp;cursor | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The cursor used to get the next page of results. Use the cursor to set the request's `after` or `before` parameter depending on whether you're paging forwards or backwards through the results.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_videos_delete_videos

**Twitch Endpoint:** [Delete Videos](https://dev.twitch.tv/docs/api/reference/#delete-videos)

This function deletes one or more videos. You may delete past broadcasts, highlights, or uploads.

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_CHANNEL_MANAGE_VIDEOS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_videos_delete_videos(id, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The list of videos to delete. To specify more than one video, pass an array with the ID of each video to delete. You can delete a maximum of 5 videos per request. Ignores invalid video IDs.If the user doesn't have permission to delete one of the videos in the list, none of the videos are deleted.|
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
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | The list of IDs of the videos that were deleted.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>
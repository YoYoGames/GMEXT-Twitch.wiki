<a id="top"></a>

# **Analytics**

## Functions

These are the functions of this module:

* [twitch_analytics_get_extension_analytics](analytics#twitch_analytics_get_extension_analytics)
* [twitch_analytics_get_game_analytics](analytics#twitch_analytics_get_game_analytics)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_analytics_get_extension_analytics

**Twitch Endpoint:** [Get Extension Analytics](https://dev.twitch.tv/docs/api/reference/#get-extension-analytics)

Gets an analytics report for one or more extensions. The response contains the URLs used to download the reports (CSV files). [Learn More](https://dev.twitch.tv/docs/insights)

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_ANALYTICS_READ_EXTENSIONS`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_analytics_get_extension_analytics(optionals)
> ```

|Argument|Type|Description|
|----|----|----|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|- extension_id : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The extension's client ID. If specified, the response contains a report for the specified extension. If not specified, the response includes a report for each extension that the authenticated user owns.<br>- type : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The type of analytics report to get. Possible values are:<br><br>  * `"overview_v2"`<br><br>- started_at : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The reporting window's start date, in RFC3339 format. Set the time portion to zeroes (for example, `"2021-10-22T00:00:00Z"`).<br><br>  The start date must be on or after January 31, 2018. If you specify an earlier date, the API ignores it and uses January 31, 2018. If you specify a start date, you must specify an end date. If you don't specify a start and end date, the report includes all available data since January 31, 2018.<br><br>  The report contains one row of data for each day in the reporting window.<br><br>- ended_at : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The reporting window's end date, in RFC3339 format. Set the time portion to zeroes (for example, `"2021-10-27T00:00:00Z"`). The report is inclusive of the end date.<br><br>  Specify an end date only if you provide a start date. Because it can take up to two days for the data to be available, you must specify an end date that's earlier than today minus one to two days. If not, the API ignores your end date and uses an end date that is today minus one to two days.<br><br>- first : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The maximum number of report URLs to return per page in the response. The minimum page size is 1 URL per page and the maximum is 100 URLs per page. The default is 20.<br><br>  **NOTE**: While you may specify a maximum value of 100, the response will contain at most 20 URLs per page.<br><br>- after : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The cursor used to get the next page of results. The **Pagination** struct in the response contains the cursor's value. [Read More](https://dev.twitch.tv/docs/api/guide#pagination)<br><br>  This parameter is ignored if the `extension_id` parameter is set.|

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
| ------ | ---- | ----------- |
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) | A list of reports. The reports are returned in no particular order; however, the data within each report is in ascending order by date (newest first). The report contains one row of data per day of the reporting window; the report contains rows for only those days that the extension was used. The array is empty if there are no reports. |
| &nbsp;├──&nbsp;extension_id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) | An ID that identifies the extension that the report was generated for. |
| &nbsp;├──&nbsp;URL | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) | The URL that you use to download the report. The URL is valid for 5 minutes. |
| &nbsp;├──&nbsp;type | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) | The type of report. |
| &nbsp;├──&nbsp;date_range | [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) | The reporting window's start and end dates, in RFC3339 format. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──&nbsp;started_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) | The reporting window's start date. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──&nbsp;ended_at | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) | The reporting window's end date. |
| &nbsp;└──&nbsp;pagination | [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) | Contains the information used to page through the list of results. The object is empty if there are no more pages left to page through. [Read More](https://dev.twitch.tv/docs/api/guide#pagination) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──&nbsp;cursor | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) | The cursor used to get the next page of results. Use the cursor to set the request's `after` parameter. |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_analytics_get_game_analytics

**Twitch Endpoint:** [Get Game Analytics](https://dev.twitch.tv/docs/api/reference/#get-game-analytics)

This function gets an analytics report for one or more games. The response contains the URLs used to download the reports (CSV files). [Learn more](https://dev.twitch.tv/docs/insights)

> [!NOTE]
>
>  Requires a [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens) that includes the [TWITCH_SCOPE](auth#twitch_scope): `TWITCH_SCOPE_ANALYTICS_READ_GAMES`.

<br>

**Syntax:**

> ```gml
> twitch_analytics_get_game_analytics(optionals)
> ```

|Argument|Type|Description|
|----|----|----|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- game_id : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The game's client ID. If specified, the response contains a report for the specified game. If not specified, the response includes a report for each of the authenticated user's games.<br>- type : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The type of analytics report to get. Possible values are:<br><br>  * `"overview_v2"`<br><br>- started_at : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The reporting window's start date, in RFC3339 format. Set the time portion to zeroes (for example, `"2021-10-22T00:00:00Z"`). If you specify a start date, you must specify an end date.<br><br>  The start date must be within one year of today's date. If you specify an earlier date, the API ignores it and uses a date that's one year prior to today's date. If you don't specify a start and end date, the report includes all available data for the last 365 days from today.<br><br>  The report contains one row of data for each day in the reporting window.<br><br>- ended_at : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The reporting window's end date, in RFC3339 format. Set the time portion to zeroes (for example, 2021-10-22T00:00:00Z). The report is inclusive of the end date.<br><br>  Specify an end date only if you provide a start date. Because it can take up to two days for the data to be available, you must specify an end date that's earlier than today minus one to two days. If not, the API ignores your end date and uses an end date that is today minus one to two days.<br><br>- first : [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) : The maximum number of report URLs to return per page in the response. The minimum page size is 1 URL per page and the maximum is 100 URLs per page. The default is 20.<br><br>  **NOTE**: While you may specify a maximum value of 100, the response will contain at most 20 URLs per page.<br><br>- after : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : The cursor used to get the next page of results. The **Pagination** struct in the response contains the cursor's value. [Read more](https://dev.twitch.tv/docs/api/guide#pagination)<br><br>  This parameter is ignored if `game_id` parameter is set.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>
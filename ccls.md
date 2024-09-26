<a id="top"></a>

# **CCLs (Content Classification Labels)**

## Functions

These are the functions of this module:

* [twitch_ccls_get_content_classification_labels](entitlements#twitch_ccls_get_content_classification_labels)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# twitch_ccls_get_content_classification_labels

**Twitch Endpoint:** [Get Content Classification Labels](https://dev.twitch.tv/docs/api/reference/#get-content-classification-labels)

This function gets information about Twitch content classification labels.

> [!NOTE]
>
>  Requires an [app access token](https://dev.twitch.tv/docs/authentication#app-access-tokens) or [user access token](https://dev.twitch.tv/docs/authentication#user-access-tokens).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> twitch_ccls_get_content_classification_labels(optionals, callback_success, callback_failed)
> ```

|Argument|Type|Description|
|----|----|----|
|optionals|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The optional parameters to be passed into the function:<br><br>- `locale` : [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) : Locale for the Content Classification Labels. You may specify a maximum of 1 locale. Default: `"en-US"`. Supported locales: `"bg-BG"`, `"cs-CZ"`, `"da-DK"`, `"da-DK"`, `"de-DE"`, `"el-GR"`, `"en-GB"`, `"en-US"`, `"es-ES"`, `"es-MX"`, `"fi-FI"`, `"fr-FR"`, `"hu-HU"`, `"it-IT"`, `"ja-JP"`, `"ko-KR"`, `"nl-NL"`, `"no-NO"`, `"pl-PL"`, `"pt-BT"`, `"pt-PT"`, `"ro-RO"`, `"ru-RU"`, `"sk-SK"`, `"sv-SE"`, `"th-TH"`, `"tr-TR"`, `"vi-VN"`, `"zh-CN"`, `"zh-TW"`|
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
| data | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | A list that contains information about the available content classification labels.  |
| &nbsp;└──&nbsp;content_classification_labels | [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)  | The list of CCLs available.  |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──&nbsp;id | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Unique identifier for the CCL.  |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──&nbsp;description | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Localized description of the CCL.  |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──&nbsp;name | [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)  | Localized name of the CCL.  |

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This method is triggered on failure.

<br>

<br>
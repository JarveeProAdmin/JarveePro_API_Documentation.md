# JarveePro API Documentation

## 1. Overview

The JarveePro API communicates with the main JarveePro program (or server) via a TCP Socket:
*   **Client Sends:** `SocketSendCommand` (JSON)
*   **Server Returns:** HTTP response text (Status Line + Headers + Blank Line + JSON body), with the body deserialized into `SocketData`.

## 2. Transmission Protocol (For implementation in other languages)

### 2.1 Request Format

After connecting to `IP:Port` via TCP, the client sends a UTF-8 encoded JSON string directly:

```json
{
"Platform": "Facebook",
"Type": "GetCategorys",
"Data": null
}
```

Field meanings: `Platform`, `Type` (Command), `Data` (Additional Data).

**Note:** The SDK sends the data without a packet length prefix or a delimiter; the server needs to determine the end of the read operation independently.

### 2.2 Response Format

The server returns an HTTP-style text block (the SDK uses `\r\n` as a separator), and the body is parsed as JSON into `SocketData`.

## 3. Enumeration Definitions

### 3.1 PlatformType

`Facebook`, `Instagram`, `Twitter`, `YouTube`, `TikTok`

### 3.2 CommandType

`Url`, `SearchText`, `Text`, `SubText`, `PhotoPath`, `SubPhotoPath`, `VideoPath`, `SmallText`, `LargeText`, `TagText`, `ListText`, `ScreenPhotoPath`

### 3.3 ParameterKey

`Url`, `SearchText`, `Text`, `SubText`, `PhotoPath`, `SubPhotoPath`, `VideoPath`, `SmallText`, `LargeText`, `TagText`, `ListText`, `ScreenPhotoPath`

### 3.4 TaskStatus / BrowserType / RunType

*   **TaskStatus:** `Waiting`, `Running`, `Success`, `Fail`, `Stop`, `Ready`
*   **BrowserType:** `DriverBrowser`, `BrowserNew`, `None`
*   **RunType:** `None`, `Delay`, `While`

### 3.5 AccountStatus

`Running`, `Normal`, `Unknown`, `Locked`, `Failed`, `Semi_Lockdown`, `Limit`

### 3.6 AIModelEnum

`SpinnerChief`, `ChatGPT`, `DeepSeek`, `AmazonClaude`

## 4. Core Data Structures

### 4.1 SocketSendCommand (Request)

| Field | Type | Notes/Default |
| :--- | :--- | :--- |
| Platform | PlatformType | |
| Type | CommandType | |
| Data | object | |

### 4.2 SocketData (Response)

| Field | Type | Notes/Default |
| :--- | :--- | :--- |
| Status | bool | |
| Message | string | |
| CategoryInfoList | List<Category> | |
| AccountList | List<Account> | |
| TaskList | List<TaskBase> | |
| Limit | PageListLimit | |

### 4.3 PageListLimit (Pagination/Query)

| Field | Type | Notes/Default |
| :--- | :--- | :--- |
| PageIndex | int | |
| PageSize | int | 50 |
| PageTotal | int | |
| CountTotal | int | |
| SearchData | object | |

### 4.4 Category (Group)

| Field | Type | Notes/Default |
| :--- | :--- | :--- |
| CategoryType | PlatformType | |
| CategoryName | string | |
| Id | string | |

### 4.5 Account

| Field | Type | Notes/Default |
| :--- | :--- | :--- |
| Platform | PlatformType | |
| Category | string | |
| Username | string | |
| Password | string | |
| Cookie | string | |
| AuthToken | string | |
| Phone | string | |
| PhoneKey | string | |
| EmailId | string | |
| MailInfo | Email | |
| Proxy | string | |
| ProxyId | string | |
| Useragent | string | |
| EmailLogin | bool | |
| _2faKey | string | |
| Description | string | |
| UserID | string | |
| Name | string | |
| Country | string | |
| Gender | int | |
| Following | int | |
| Followers | int | |
| Tweets | int | |
| FavouritesCount | int | |
| FriendsCount | int | |
| IsBlueVerified | bool | false |
| IsFollowedBy | bool | |
| IsFollowing | bool | |
| CanDM | bool | |
| Status | AccountStatus | |
| Tag | string | |

### 4.6 Email

| Field | Type | Notes/Default |
| :--- | :--- | :--- |
| Username | string | |
| Password | string | |
| Token | string | |
| ClientId | string | |
| EmailServerId | string | |
| Server | EmailServer | |
| RecoveryEmailId | string | |
| RecoveryEmail | Email | |

### 4.7 EmailServer

| Field | Type | Notes/Default |
| :--- | :--- | :--- |
| Scope | string | |
| Server | string | |
| Port | int | |
| Protocol | Protocol | |
| SSL | bool | |

### 4.8 TaskBase (Task)

| Field | Type | Notes/Default |
| :--- | :--- | :--- |
| Platform | PlatformType | |
| Name | string | |
| Description | string | |
| TaskType | string | |
| Tag | string | |
| AccountJson | string | |
| TaskAccounts | List<Account.Account> | |
| TaskUnits | List<TaskUnit> | |
| MainUseParam | bool | |
| AccountUseNum | int | 1 |
| UnitIndex | int | |
| MainKey | string | |
| ParameterJson | string | |
| IsAIEnabled | bool | |
| IsMonitor | bool | |
| TaskSettingJson | string | |
| Schedule | float | |
| Status | TaskStatus | |
| BrowserType | BrowserType | |
| RunType | RunType | |
| IsRun | bool | |
| RunTime | DateTime | |
| RunTimeNum | int | |
| AccountIds | List<string> | (computed from AccountJson) |
| Parameter | Dictionary<string, TaskParameter> | (computed from ParameterJson) |
| Success | int | (thread-safe counter) |
| Fail | int | (thread-safe counter) |

### 4.9 TaskParameter

| Field | Type | Notes/Default |
| :--- | :--- | :--- |
| Parameters | List<string> | |
| SingleUseData | MaMi | new MaMi() |
| UseNoData | bool | |
| AccountUseNum | int | 1 |
| UnitUseNum | MaMi | new MaMi() |
| UseNum | int | 100 |
| RandomUse | bool | |
| AiSetting | AiSetting | |
| Min | int | 1 |
| Max | int | 1 |
| Enabled | bool | |
| Language | string | |
| Website | string | |
| Module | string | |
| AIMode | AIModelEnum | |

### 4.10 TaskParam

| Field | Type | Notes/Default |
| :--- | :--- | :--- |
| Args | Dictionary<string,string> | |

### 4.11 TaskUnit

| Field | Type | Notes/Default |
| :--- | :--- | :--- |
| AccountID | string | |
| Account | Account.Account | |
| TaskId | string | |
| Task | TaskBase | |
| Platform | PlatformType | |
| TaskType | string | |
| TaskIndex | int | |
| TaskDataJson | string | |
| TaskResults | bool | |
| Message | string | |
| StartTime | DateTime | |
| EndTime | DateTime | |
| TaskData | TaskParam | (computed from TaskDataJson) |

## 5. API Reference (ApiServer Public Methods)

### 5.1 Method List

| Method | Parameters | Command (Type) | Platform | Data |
| :--- | :--- | :--- | :--- | :--- |
| AddCategory | PlatformType platform, string CatoryName | `AddCategory` | `platform` | `CatoryName` |
| UpdateCategory | Category category | `UpdateCategory` | `category.CategoryType` | `category` |
| GetCategorys | PlatformType platform | `GetCategorys` | `platform` | |
| DeleteCategory | Category category | `DeleteCategory` | `category.CategoryType` | `category` |
| AddAccount | Account.Account account | `AccountAdd` | `account.Platform` | `account` |
| AddListAccount | List<Account.Account> accounts, PlatformType type | `AccountAddList` | `type` | `accounts` |
| UpdateAccount | Account.Account account | `UpdateAccount` | `account.Platform` | `account` |
| AccountVery | Account.Account account | `AccountVery` | `account.Platform` | `account` |
| AccountDelete | Account.Account account | `AccountDelete` | `account.Platform` | `account` |
| GetAccountList | PageListLimit limit, PlatformType type | `GetAccountList` | `type` | `limit` |
| AddTask | TaskBase task | `CreateTask` | `task.Platform` | `task` |
| UpdateTask | TaskBase task | `UpdateTask` | `task.Platform` | `task` |
| RunTask | string taskId, PlatformType type | `RunTask` | `type` | `taskId` |
| StopTask | string taskId, PlatformType type | `StopTask` | `type` | `taskId` |
| DeleteTask | TaskBase task | `DeleteTask` | `task.Platform` | `task` |
| CheckTask | TaskBase task | `CheckTask` | `task.Platform` | `task` |
| GetListTask | PlatformType type, PageListLimit limit | `GetTaskList` | `type` | `limit` |

## 6. Task Types and Parameter Requirements (TaskType)

`TaskBase.TaskType` must be the `ToString()` value of the corresponding platform's `TaskType` enum. Task parameters are passed via `task.Parameter`, where the Key is the string value of `ParameterKey`.

### TaskType Parameter Requirements

For each `TaskType` below, the table lists which inputs are expected based on the `[TaskParameterKey]` attribute:
*   **Inputs:** what the UI expects (URL/Text/Photo/Video/Setting etc).
*   **ParameterKeys:** which `ParameterKey` entries you should fill in `TaskBase.Parameter`.
*   **MainKey:** recommended primary key (if defined in attribute).
*   **SettingType:** if present, serialize this Setting class into `TaskBase.TaskSettingJson`.

#### Facebook

| TaskType | Inputs | Parameter Keys | MainKey | SettingType |
| :--- | :--- | :--- | :--- | :--- |
| AcceptFriendRequest | | | | `FacebookAcceptFriendRequestSetting` |
| AddBioInformation | Text (Bio Information Text) | `Text` | `Text` | |
| AddFriends | Url (User Url) | `Url` | `Url` | |
| ChangeCoverPhoto | PhotoPath (PhotoPath) | `PhotoPath` | `PhotoPath` | |
| ChangeLanguage | | | | `FacebookLanguageSetting` |
| ChangeName | Text (Name Text) | `Text` | `Text` | |
| ChangeProfileName | Text (Profile Name Text) | `Text` | `Text` | |
| ChangeProfilePicture | PhotoPath (PhotoPath) | `PhotoPath` | `PhotoPath` | |
| Comment | Url (Post Url), Text (Comment Text), PhotoPath (Photo Path) | `Url`, `Text`, `PhotoPath` | `Text`, `PhotoPath` | |
| FollowPage | Url (Page Url) | `Url` | `Url` | |
| JoinGroup | Url (Group Url) | `Url` | `Url` | |
| LikeCommentByLink | Url (Comment Url) | `Url` | `Url` | |
| LikePage | Url (Page Url) | `Url` | `Url` | |
| LikePost | Url (Post Url) | `Url` | `Url` | `FacebookLikeSetting` |
| NewPost | Text (Post Text), PhotoPath (Photo Path), VideoPath (Video Path) | `Text`, `PhotoPath`, `VideoPath` | `Text`, `PhotoPath`, `VideoPath` | `FacebookPostSetting` |
| PostToGroup | Url (Group Url), Text (Post Text), PhotoPath (Photo Path), VideoPath (Video Path) | `Url`, `Text`, `PhotoPath`, `VideoPath` | `Text`, `PhotoPath`, `VideoPath` | `FacebookPostGroupSetting` |
| PostToPage | Url (Page Url), Text (Post Text), PhotoPath (Photo Path), VideoPath (Video Path) | `Url`, `Text`, `PhotoPath`, `VideoPath` | `Text`, `PhotoPath`, `VideoPath` | |
| ReplayComment | Url (Comment Url), Text (Comment Text), PhotoPath (Photo Path) | `Url`, `Text`, `PhotoPath` | `Text`, `PhotoPath` | |
| ReportPages | Url (Page Url) | `Url` | `Url` | `FacebookWatchVideoSetting` |
| ReportPosts | Url (Post Url) | `Url` | `Url` | `FacebookWatchVideoSetting` |
| ReportUser | Url (User Url) | `Url` | `Url` | `FacebookWatchVideoSetting` |
| SearchCommentByPost | Url (Post Url) | `Url` | `Url` | `FacebookSearchCommentSetting` |
| SendMessage | Url (User Url), Text (Message Text) | `Url`, `Text` | `Text` | |
| SharePost | Url (Post Url), Text (Share Text) | `Url`, `Text` | `Text` | |
| WatchVideo | SearchText (Search Text), Text (Share Text) | `SearchText`, `Text` | `SearchText` | `FacebookWatchVideoSetting` |
| WatchVideoByLink | | | | |

#### Instagram

| TaskType | Inputs | Parameter Keys | MainKey | SettingType |
| :--- | :--- | :--- | :--- | :--- |
| ChangeName | Text (Name Text) | `Text` | `Text` | |
| ChangeProfilePicture | PhotoPath (PhotoPath) | `PhotoPath` | `PhotoPath` | |
| ChangeUsername | Text (Username Text) | `Text` | `Text` | |
| Comment | Url (Post Url), Text (Comment Text) | `Url`, `Text` | `Text` | |
| Follow | Url (User Url) | `Url` | `Url` | |
| FollowFollowings | Url (User Url) | `Url` | `Url` | `InstagramFollowFollowersSetting` |
| FollowFollowsers | Url (User Url) | `Url` | `Url` | `InstagramFollowFollowersSetting` |
| LikeComment | Url (Comment Url) | `Url` | `Url` | |
| LikePost | Url (Post Url) | `Url` | `Url` | |
| Post | Text (Post Text), PhotoPath (Photo Path), VideoPath (Video Path) | `Text`, `PhotoPath`, `VideoPath` | `PhotoPath`, `VideoPath` | `InstagramPostSetting` |
| ReplyComment | Url (Comment Url), Text (Comment Text) | `Url`, `Text` | `Text` | |
| SendMessage | Url (User Url), Text (Message Text), PhotoPath (Photo Path), VideoPath (Video Path) | `Url`, `Text`, `PhotoPath`, `VideoPath` | `Text`, `PhotoPath`, `VideoPath` | |
| Share | Url (Post Url), Text (Share User Text) | `Url`, `Text` | `Text` | |
| UnFollow | Url (User Url) | `Url` | `Url` | |
| ViewStoriesReels | | | | |

#### TikTok

| TaskType | Inputs | Parameter Keys | MainKey | SettingType |
| :--- | :--- | :--- | :--- | :--- |
| Comment | Url (Post Url), Text (Comment Text) | `Url`, `Text` | `Text` | |
| Favorite | Url (Post Url) | `Url` | `Url` | |
| Follow | Url (User Url) | `Url` | `Url` | |
| Like | Url (Post Url) | `Url` | `Url` | |
| Post | Text (Title Text), PhotoPath (Photo Path), VideoPath (Video Path), TagText (Label Text), ListText (User Text) | `Text`, `PhotoPath`, `VideoPath`, `TagText`, `ListText` | `VideoPath` | |
| SearchFollowerByUser | Url (User Url) | `Url` | `Url` | |
| SearchFollowingByUser | Url (User Url) | `Url` | `Url` | |
| SearchLive | SearchText (Search Text) | `SearchText` | `SearchText` | `TikTokSearchSetting` |
| SearchLiveUser | SearchText (Search Text) | `SearchText` | `SearchText` | `TikTokSearchSetting` |
| SearchPeople | SearchText (Search Text) | `SearchText` | `SearchText` | `TikTokSearchSetting` |
| SendMessage | Url (User Url), Text (Message Text) | `Url`, `Text` | `Text` | |
| SerarchVideo | SearchText (Search Text) | `SearchText` | `SearchText` | `TikTokSearchSetting` |
| SerarchVideoByUser | Url (User Url) | `Url` | `Url` | `TikTokSearchSetting` |
| SerarchVideoUser | SearchText (Search Text) | `SearchText` | `SearchText` | `TikTokSearchSetting` |
| Share | Url (Post Url) | `Url` | `Url` | |
| WatchVideo | | | | |

#### Twitter

| TaskType | Inputs | Parameter Keys | MainKey | SettingType |
| :--- | :--- | :--- | :--- | :--- |
| AddWebsite | Text (Name Text) | `Text` | `Text` | |
| BlockUser | Url (User Url) | `Url` | `Url` | |
| ChangeBirthDate | Text (BirthDate) | `Text` | `Text` | `TwitterChangeBirthdateSetting` |
| ChangeLanguage | | | | `TwitterLanguageSetting` |
| ChangeProfileName | Text (Profile Name Text) | `Text` | `Text` | |
| ChangeUsername | Text (Username Text) | `Text` | `Text` | |
| FollowHisFollowers | Url (User Url) | `Url` | `Url` | `TwitterFollowHisSetting` |
| FollowHisFollowings | Url (User Url) | `Url` | `Url` | `TwitterFollowHisSetting` |
| FollowUser | Url (User Url) | `Url` | `Url` | |
| LikeTweet | Url (Post Url) | `Url` | `Url` | |
| ReplyTweet | Url (Post Url), Text (Comment Text), PhotoPath (Photo Path), VideoPath (Video Path) | `Url`, `Text`, `PhotoPath`, `VideoPath` | `Text`, `PhotoPath`, `VideoPath` | |
| ReportTweet | | | | `TwitterReportSetting` |
| Retweet | Url (Post Url), Text (Comment Text), PhotoPath (Photo Path) | `Url`, `Text`, `PhotoPath` | `Text`, `PhotoPath` | |
| SendMessage | Url (Post Url), Text (Message Text), PhotoPath (Photo Path), VideoPath (Video Path) | `Url`, `Text`, `PhotoPath`, `VideoPath` | `Text`, `PhotoPath`, `VideoPath` | |
| SetupProfile | Text (Bio Text), SubText (Location Text), PhotoPath (Avatar Path), SubPhotoPath (Banner Path) | `Text`, `SubText`, `PhotoPath`, `SubPhotoPath` | `Text`, `SubText`, `PhotoPath`, `SubPhotoPath` | |
| Tweet | | | | |

#### Youtube

| TaskType | Inputs | Parameter Keys | MainKey | SettingType |
| :--- | :--- | :--- | :--- | :--- |
| ChangeLanguage | | | | `YoutubeChangeLanguageSetting` |
| ChangeProfileName | Text (Profile Name Text) | `Text` | `Text` | |
| Comment | Url (Post Url), Text (Comment Text) | `Url`, `Text` | `Text` | |
| DislikeVideos | Url (Post Url) | `Url` | `Url` | |
| LikeComment | Url (Comment Url) | `Url` | `Url` | |
| LikeVideos | Url (Post Url) | `Url` | `Url` | |
| ReplyComment | Url (Comment Url), Text (Comment Text) | `Url`, `Text` | `Text` | |
| ReportVideo | Url (Post Url) | `Url` | `Url` | `YoutubeReportSetting` |
| Subsribe | Url (Channel Url) | `Url` | `Url` | |
| UploadVideo | Text (Title Text), PhotoPath (Thumbnail Photo Path), SubPhotoPath (End Screen Photo), VideoPath (Video Path), SmallText (Location Text), LargeText (Description Text), TagText (Tag Text), ListText (PlayList Text) | `Text`, `PhotoPath`, `SubPhotoPath`, `VideoPath`, `SmallText`, `LargeText`, `TagText`, `ListText` | `VideoPath` | `YoutubeUploadVideoSetting` |
| WatchVideo | | | | |

## 7. SettingJson (Task Setting Object)

Many tasks require `TaskBase.TaskSettingJson`, which is typically the JSON serialization of a `Setting` class.

**Example: Facebook Post (`FacebookPostSetting`)**

```csharp
var settingJson = JsonConvert.SerializeObject(new
FacebookPostSetting {
PostPublic = true,
SetPublicAsDefault = true
});
task.TaskSettingJson = settingJson;
```

The following lists the `Setting` classes and their fields in the project:

# JarveePro API - Complete Setting Class Field List

**Source:** JarveeProApi client project source code (`setting` directory). This table lists all public fields/properties of each `Setting` class, along with their type and default/initialization value.

**Note:** The default/initialization value prioritizes explicit initialization in the code (e.g., `= true` / `= -1`). If not explicitly initialized, the C# implicit default value is noted (value types are `0`/`false`; reference types are `null`).

### Setting Class Index

*   `FacebookAcceptFriendRequestSetting`
*   `FacebookLanguageSetting`
*   `FacebookLikeSetting`
*   `FacebookPostGroupSetting`
*   `FacebookPostSetting`
*   `FacebookReportSetting`
*   `FacebookSearchCommentSetting`
*   `FacebookWatchVideoSetting`
*   `InstagramFollowFollowersSetting`
*   `InstagramPostSetting`
*   `InstagramViewStoriesReelsSetting`
*   `TikTokSearchSetting`
*   `TikTokWatchVideoSetting`
*   `TwitterChangeBirthdateSetting`
*   `TwitterFollowHisSetting`
*   `TwitterLanguageSetting`
*   `TwitterReportSetting`
*   `TwitterTweetSetting`
*   `YoutubeChangeLanguageSetting`
*   `YoutubeReportSetting`
*   `YoutubeUploadVideoSetting`
*   `YoutubeWatchVideoSetting`

### FacebookAcceptFriendRequestSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| IsAssentAll | bool | Uninitialized (C# default: `false`) |
| AssentCount | int | Uninitialized (C# default: `0`) |
| AddList | string[] | Uninitialized (C# default: `null`) |
| BlackList | string[] | Uninitialized (C# default: `null`) |

### FacebookLanguageSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| Language | string | Uninitialized (C# default: `null`) |

### FacebookLikeSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| IsRandom | bool | Uninitialized (C# default: `false`) |
| Type | LikeType | Uninitialized (C# default: `null`) |

### FacebookPostGroupSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| IsCloseComments | bool | Uninitialized (C# default: `false`) |

### FacebookPostSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| PostPublic | bool | Uninitialized (C# default: `false`) |
| SetPublicAsDefault | bool | Uninitialized (C# default: `false`) |

### FacebookReportSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| BlockPage | bool | Uninitialized (C# default: `false`) |
| HideAllPage | bool | Uninitialized (C# default: `false`) |
| RemoveDuplicate | bool | Uninitialized (C# default: `false`) |
| WhyReporting | string | Uninitialized (C# default: `null`) |
| HowViolent | string | Uninitialized (C# default: `null`) |

### FacebookSearchCommentSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| PerPageMin | int | Uninitialized (C# default: `0`) |
| PerPageMax | int | Uninitialized (C# default: `0`) |

### FacebookWatchVideoSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| FollowVideoOwneronHour | int | Uninitialized (C# default: `0`) |
| FollowVideoOwneronMinutes | int | Uninitialized (C# default: `0`) |
| FollowVideoOwneronSecondes | int | Uninitialized (C# default: `0`) |
| FollowVideoOwnerAfterSecondPlaying | int | Uninitialized (C# default: `0`) |
| ShareVideoAfterSecondPlaying | int | Uninitialized (C# default: `0`) |
| LikeSetting | FacebookLikeSetting | Uninitialized (C# default: `null`) |
| AutoFollowOnVideoEnd | bool | Uninitialized (C# default: `false`) |
| Follow | bool | Uninitialized (C# default: `false`) |
| Like | bool | Uninitialized (C# default: `false`) |
| Share | bool | Uninitialized (C# default: `false`) |

### InstagramFollowFollowersSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| FollowPerUrlMin | int | Uninitialized (C# default: `0`) |
| FollowPerUrlMax | int | Uninitialized (C# default: `0`) |

### InstagramPostSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| Cropping | string | Uninitialized (C# default: `null`) |

### InstagramViewStoriesReelsSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| WatchTimeMin | int | Uninitialized (C# default: `0`) |
| WatchTimeMax | int | Uninitialized (C# default: `0`) |
| WatchTimeFull | bool | Uninitialized (C# default: `false`) |

### TikTokSearchSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| SearchMin | int | `10` |
| SearchMax | int | `10` |

### TikTokWatchVideoSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| PlaybackTimeMin | int | Uninitialized (C# default: `0`) |
| PlaybackTimeMax | int | Uninitialized (C# default: `0`) |
| LikeAfterNum | int | Uninitialized (C# default: `0`) |
| SubscribeAfterNum | int | Uninitialized (C# default: `0`) |
| IsShare | bool | Uninitialized (C# default: `false`) |
| ShareAfterNum | int | Uninitialized (C# default: `0`) |
| PlaybackTime | bool | Uninitialized (C# default: `false`) |
| LikeAfter | bool | Uninitialized (C# default: `false`) |
| SubscribeAfter | bool | Uninitialized (C# default: `false`) |

### TwitterChangeBirthdateSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| MonthAndDay | string | Uninitialized (C# default: `null`) |
| Year | string | Uninitialized (C# default: `null`) |
| WhoSee | bool | Uninitialized (C# default: `false`) |

### TwitterFollowHisSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| SessionMin | int | Uninitialized (C# default: `0`) |
| SessionMax | int | Uninitialized (C# default: `0`) |
| Session | bool | Uninitialized (C# default: `false`) |

### TwitterLanguageSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| Language | string | Uninitialized (C# default: `null`) |

### TwitterReportSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| One | string | Uninitialized (C# default: `null`) |
| Two | string | Uninitialized (C# default: `null`) |

### TwitterTweetSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| SufixP | PreheatParam | Uninitialized (C# default: `null`) |
| PrefixP | PreheatParam | Uninitialized (C# default: `null`) |

### YoutubeChangeLanguageSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| Language | string | Uninitialized (C# default: `null`) |

### YoutubeReportSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| Why | string | Uninitialized (C# default: `null`) |
| Reason | string | Uninitialized (C# default: `null`) |

### YoutubeUploadVideoSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| Thumbnail_Upload | bool | Uninitialized (C# default: `false`) |
| Thumbnail_AutoGeneratedIndex | int | Uninitialized (C# default: `0`) |
| AudienceKids | bool | Uninitialized (C# default: `false`) |
| Audience18Plus | bool | Uninitialized (C# default: `false`) |
| AlteredContent | bool | Uninitialized (C# default: `false`) |
| ContainsAd | bool | Uninitialized (C# default: `false`) |
| AllowAutomaticChapters | bool | `true` |
| AllowAutomaticPlaces | bool | `true` |
| AllowAutomaticConcepts | bool | `true` |
| ShowLikeViewers | bool | `true` |
| Language | int | `-1` |
| Caption | int | Uninitialized (C# default: `0`) |
| License | int | Uninitialized (C# default: `0`) |
| AllowEmbedding | bool | `true` |
| PublishSubscriptionsAndNotifySubscribers | bool | `true` |
| ShortsRemixing | int | Uninitialized (C# default: `0`) |
| Category | int | `10` |
| Comments | int | Uninitialized (C# default: `0`) |
| Moderation | int | `1` |
| SortBy | int | Uninitialized (C# default: `0`) |
| RecordingDate | DateTime[] | Uninitialized (C# default: `null`) |
| Visibility | int | `2` |
| Premiere | bool | Uninitialized (C# default: `false`) |

### YoutubeWatchVideoSetting

| Field/Property | Type | Default/Initialization |
| :--- | :--- | :--- |
| PlaybackTimeMin | int | `30` |
| PlaybackTimeMax | int | `30` |
| LikeAfterNum | int | Uninitialized (C# default: `0`) |
| SubscribeAfterNum | int | Uninitialized (C# default: `0`) |
| IsShare | bool | Uninitialized (C# default: `false`) |
| ShareAfterNum | int | Uninitialized (C# default: `0`) |
| PlaybackTime | bool | Uninitialized (C# default: `false`) |
| LikeAfter | bool | Uninitialized (C# default: `false`) |
| SubscribeAfter | bool | Uninitialized (C# default: `false`) |

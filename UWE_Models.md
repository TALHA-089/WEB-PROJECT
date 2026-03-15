# UWE Modeling Artifacts — Aurabeat

## AI-Powered Music Generation Platform

> **Methodology:** UML-based Web Engineering (UWE)  
> **Source:** SRS.md v1.0 — Aurabeat  
> **Date:** March 12, 2026

---

## 1️⃣ SRS Analysis Summary

### System Actors

| Actor | Description | Key Interactions |
|-------|-------------|-----------------|
| **Casual Creator** | Hobbyists generating music for fun/social media | Easy Mode creation, library browsing |
| **Professional Musician** | Artists using AI for ideation & production | Custom Mode, editing, stem separation |
| **Content Creator** | YouTubers/podcasters needing background music | Music & speech creation, downloads |
| **Developer** | Engineers integrating via API | API Platform, API keys, SDK usage |
| **Enterprise User** | Businesses licensing at scale | Custom plans, full API access |
| **Administrator** | Internal staff managing the platform | Admin dashboard, user/content moderation |

### Core Entities

| Entity | Purpose |
|--------|---------|
| **User** | Registered account with profile, credentials, role, and Gold balance |
| **Track** | AI-generated music piece with metadata, audio files, and version history |
| **Playlist** | User-defined collection of tracks |
| **GenerationJob** | Async task record for music/speech generation on GPU |
| **Subscription** | Active billing plan tier (Free → Enterprise) |
| **CreditTransaction** | Ledger entry for Gold credit debits/credits |
| **APIKey** | Developer authentication token for REST API access |
| **Notification** | In-app or email alert (generation done, low credits, etc.) |
| **ReferenceAudio** | Uploaded audio file used to guide AI generation |
| **StyleTag** | Predefined genre/mood chip (e.g. "Reggaeton", "Lo-fi") |
| **VoicePreset** | AI voice configuration for speech or vocal synthesis |

### Key Relationships

- A **User** *creates* many **Tracks** and *owns* many **Playlists**.
- A **User** *has* exactly one **Subscription** and many **CreditTransactions**.
- A **Track** *is produced by* one **GenerationJob** and *has* many **TrackVersions**.
- A **Playlist** *contains* many **Tracks** (M:N via PlaylistTrack).
- A **User** *generates* many **APIKeys** and *receives* many **Notifications**.

### Functional Requirement Groups

1. **Authentication & Account** — Registration, login, OAuth, profile, password reset
2. **AI Music Creation** — Easy/Custom modes, lyrics, style, vocal, reference audio, generation
3. **AI Speech Creation** — Text-to-speech with voice presets
4. **Music Editing** — Extend, remix, stem separation, tempo/key change, merge
5. **Library Management** — List/grid views, search, filter, sort, playlists, trash
6. **Subscription & Credits** — Plans, Gold system, payments via Stripe
7. **API Platform** — REST endpoints, keys, rate limiting, webhooks, docs
8. **Notifications** — In-app, email, preferences
9. **Social & Community** — Referrals, affiliates, sharing, public profiles
10. **Search** — Global search with autocomplete
11. **i18n** — Multi-language support
12. **Admin Panel** — User management, analytics, moderation, configuration

### User Workflows

1. **Registration → Verification → Login → Dashboard**
2. **Select Mode → Configure Parameters → Create → View Results → Download/Save**
3. **Open Library → Browse/Search → Play → Edit → Save**
4. **Subscribe → Payment → Upgraded Features**
5. **Generate API Key → Integrate → Make API Calls**
6. **Admin Login → Manage Users/Content → View Analytics**

### UI Pages (from SRS §4.1)

| Page | Description |
|------|-------------|
| Home/Dashboard | Landing after login, overview |
| Create Music | Easy/Custom mode creation form + results panel |
| Create Speech | TTS input + voice selector |
| Music Edit | Waveform editor with operation controls |
| Library | Track list/grid with search, filter, playlists |
| Subscribe | Plan comparison, upgrade/downgrade |
| API Platform | Docs, key management, usage stats |
| Notifications | Alert list, read/unread, preferences |
| Profile/Settings | Avatar, name, preferences, account |
| Admin Dashboard | User mgmt, analytics, moderation |
| Search Results | Global search output page |

---

## 2️⃣ Content Model

### Explanation

The **Content Model** captures the domain information structure of the Aurabeat platform using a UML Class Diagram (Structural Model) and a State Diagram (Behavioral Model). All entities, attributes, and relationships are derived directly from SRS §7.1 and the functional requirements in §3.

The class diagram models the core domain: `User`, `Track`, `Subscription`, `GenerationJob`, `CreditTransaction`, `Playlist`, `APIKey`, `Notification`, `ReferenceAudio`, `StyleTag`, and `VoicePreset`. Multiplicities and relationship types (association, aggregation, composition) reflect the SRS's ER model and data constraints.

### PlantUML Class Diagram — Structural Model

```plantuml
@startuml Aurabeat_Content_Model
!theme plain
skinparam classAttributeIconSize 0
skinparam classFontSize 13
skinparam packageStyle rectangle
skinparam linetype ortho

title Aurabeat — UWE Content Model (Structural)

' ──────────────── Enumerations ────────────────
enum Role {
  User
  Premium
  Admin
  SuperAdmin
}

enum SubscriptionPlan {
  free
  basic
  pro
  premier
  enterprise
}

enum SubscriptionStatus {
  active
  cancelled
  past_due
  trialing
}

enum JobStatus {
  pending
  processing
  completed
  failed
  cancelled
}

enum JobType {
  music_generation
  speech_generation
  lyrics_generation
  stem_separation
  remix
  extend
}

enum VocalGender {
  Female
  Male
}

enum TransactionType {
  credit
  debit
  refund
}

enum NotificationType {
  generation_complete
  credit_low
  subscription_change
  system_announcement
}

' ──────────────── Core Classes ────────────────
class User {
  - id : UUID <<PK>>
  - email : String <<Unique>>
  - passwordHash : String
  - displayName : String
  - avatarUrl : String
  - oauthProvider : String
  - oauthId : String
  - role : Role
  - goldBalance : Integer = 50
  - language : String = "en"
  - createdAt : Timestamp
  - updatedAt : Timestamp
  --
  + register()
  + login()
  + resetPassword()
  + updateProfile()
  + deleteAccount()
}

class Track {
  - id : UUID <<PK>>
  - userId : UUID <<FK>>
  - jobId : UUID <<FK>>
  - title : String [max 100]
  - genre : String
  - styleTags : String[]
  - durationSeconds : Integer [max 600]
  - fileUrlMp3 : String
  - fileUrlWav : String
  - fileUrlFlac : String
  - lyrics : String [max 3000]
  - vocalGender : VocalGender
  - isInstrumental : Boolean
  - isPublic : Boolean
  - createdAt : Timestamp
  --
  + play()
  + download(format)
  + share()
  + delete()
}

class TrackVersion {
  - id : UUID <<PK>>
  - trackId : UUID <<FK>>
  - versionNumber : Integer
  - fileUrl : String
  - createdAt : Timestamp
}

class Subscription {
  - id : UUID <<PK>>
  - userId : UUID <<FK>>
  - plan : SubscriptionPlan
  - stripeSubscriptionId : String
  - currentPeriodStart : Timestamp
  - currentPeriodEnd : Timestamp
  - status : SubscriptionStatus
  --
  + upgrade(plan)
  + downgrade(plan)
  + cancel()
}

class GenerationJob {
  - id : UUID <<PK>>
  - userId : UUID <<FK>>
  - type : JobType
  - parameters : JSON
  - status : JobStatus
  - creditsCharged : Integer
  - progressPercent : Integer
  - errorMessage : String
  - createdAt : Timestamp
  - completedAt : Timestamp
  --
  + submit()
  + cancel()
  + trackProgress()
}

class CreditTransaction {
  - id : UUID <<PK>>
  - userId : UUID <<FK>>
  - amount : Integer
  - type : TransactionType
  - description : String
  - referenceId : UUID
  - createdAt : Timestamp
}

class Playlist {
  - id : UUID <<PK>>
  - userId : UUID <<FK>>
  - name : String
  - description : String
  - createdAt : Timestamp
  --
  + addTrack(track)
  + removeTrack(track)
  + reorder()
}

class PlaylistTrack {
  - playlistId : UUID <<FK>>
  - trackId : UUID <<FK>>
  - position : Integer
  - addedAt : Timestamp
}

class APIKey {
  - id : UUID <<PK>>
  - userId : UUID <<FK>>
  - keyHash : String
  - keyPrefix : String
  - name : String
  - isActive : Boolean
  - createdAt : Timestamp
  - lastUsedAt : Timestamp
  --
  + revoke()
  + regenerate()
}

class Notification {
  - id : UUID <<PK>>
  - userId : UUID <<FK>>
  - type : NotificationType
  - title : String
  - message : String
  - isRead : Boolean = false
  - createdAt : Timestamp
  --
  + markAsRead()
  + delete()
}

class ReferenceAudio {
  - id : UUID <<PK>>
  - userId : UUID <<FK>>
  - fileUrl : String
  - fileType : String
  - fileSizeBytes : Integer [max 20MB]
  - extractedStyle : String
  - extractedTempo : Integer
  - createdAt : Timestamp
}

class StyleTag {
  - id : UUID <<PK>>
  - name : String
  - category : String
  - isActive : Boolean
}

class VoicePreset {
  - id : UUID <<PK>>
  - name : String
  - gender : VocalGender
  - tone : String
  - accent : String
  - isPremium : Boolean
}

' ──────────────── Relationships ────────────────
User "1" -- "0..*" Track : creates >
User "1" -- "0..*" Playlist : owns >
User "1" -- "1" Subscription : has >
User "1" -- "0..*" APIKey : generates >
User "1" -- "0..*" Notification : receives >
User "1" -- "0..*" CreditTransaction : has >
User "1" -- "0..*" ReferenceAudio : uploads >
User "1" -- "0..*" GenerationJob : submits >

Track "1" *-- "1..*" TrackVersion : has >
Track "1" -- "0..1" GenerationJob : produced by <
Track "0..*" -- "0..*" Playlist

Playlist "1" *-- "0..*" PlaylistTrack
Track "1" -- "0..*" PlaylistTrack

GenerationJob "0..*" -- "0..1" ReferenceAudio : uses >
Track "0..*" -- "0..*" StyleTag : tagged with >
Track "0..*" -- "0..1" VoicePreset : uses >

@enduml
```

### PlantUML State Diagram — Behavioral Model (GenerationJob)

The `GenerationJob` entity has the most complex lifecycle in the system (SRS §7.1, FR-2.26–2.32). This state diagram models the complete generation workflow.

```plantuml
@startuml Aurabeat_GenerationJob_StateDiagram
!theme plain
skinparam StateFontSize 13

title Aurabeat — GenerationJob State Diagram

[*] --> Pending : User clicks "Create"

state "Pending" as Pending {
  Pending : entry / validate inputs
  Pending : entry / deduct Gold credits
  Pending : entry / enqueue to job queue
}

Pending --> Processing : Worker picks up job
Pending --> Failed : Validation error

state "Processing" as Processing {
  Processing : do / AI model inference (GPU)
  Processing : do / post-process audio
  Processing : do / encode to MP3/WAV/FLAC
  Processing : do / update progressPercent
  Processing : do / send WebSocket updates
}

Processing --> Completed : Audio files ready
Processing --> Failed : System/inference error

state "Completed" as Completed {
  Completed : entry / store files in S3
  Completed : entry / create Track records (2 variations)
  Completed : entry / notify user via WebSocket
  Completed : entry / set completedAt timestamp
}

state "Failed" as Failed {
  Failed : entry / refund Gold credits (FR-6.5)
  Failed : entry / set errorMessage
  Failed : entry / notify user of failure
}

Pending --> Cancelled : User cancels
Processing --> Cancelled : User cancels

state "Cancelled" as Cancelled {
  Cancelled : entry / refund Gold credits
  Cancelled : entry / terminate worker
}

Completed --> [*]
Failed --> [*]
Cancelled --> [*]

@enduml
```

### PlantUML Sequence Diagram — Music Generation Workflow

This sequence diagram models the end-to-end interaction for the core music creation workflow (SRS §3.2 & §6.3).

```plantuml
@startuml Aurabeat_MusicGeneration_Sequence
!theme plain
skinparam sequenceParticipantFontSize 12
skinparam sequenceMessageFontSize 11

title Aurabeat — Music Generation Sequence Diagram

actor "User" as U
participant "Frontend\n(React/Next.js)" as FE
participant "API Gateway" as GW
participant "Music Generation\nService" as MGS
participant "Credit Service" as CS
queue "Job Queue\n(RabbitMQ)" as Q
participant "AI Music Engine\n(GPU Worker)" as AI
database "PostgreSQL" as DB
database "Object Storage\n(S3)" as S3
participant "WebSocket\nServer" as WS

' ---- Creation Flow ----
U -> FE : Configure parameters\n(lyrics, style, vocal, title)
U -> FE : Click "Create"
FE -> GW : POST /api/v1/generate\n{lyrics, style, vocal, title}

GW -> MGS : Forward request
MGS -> MGS : Validate inputs (FR-2.27)

alt Validation fails
  MGS --> FE : 400 INVALID_INPUT
  FE --> U : Show inline validation errors
end

MGS -> CS : Check Gold balance
CS -> DB : SELECT gold_balance FROM user

alt Insufficient credits (FR-6.4)
  CS --> MGS : Insufficient balance
  MGS --> FE : 422 INSUFFICIENT_CREDITS
  FE --> U : Show upgrade prompt
end

CS -> DB : Debit Gold credits (FR-2.28)
CS --> MGS : Credits deducted

MGS -> DB : INSERT generation_job (status=pending)
MGS -> Q : Enqueue generation job

MGS --> FE : 202 Accepted {jobId}
FE --> U : Show progress indicator (FR-2.29)

' ---- Async Processing ----
Q -> AI : Dequeue job
AI -> AI : Run model inference
AI -> AI : Post-process audio
AI -> AI : Encode MP3 / WAV / FLAC

loop Progress updates
  AI -> WS : Send progress {jobId, percent}
  WS -> FE : WebSocket push
  FE -> U : Update progress bar
end

AI -> S3 : Upload 2 audio variations (FR-2.30)
AI -> DB : INSERT 2 track records
AI -> DB : UPDATE job status = completed

AI -> WS : Send completion event
WS -> FE : WebSocket push (FR-2.32)
FE -> U : Display tracks in right panel\n(waveform, player, download)

' ---- Post Generation ----
U -> FE : Click "Play"
FE -> S3 : Stream audio via CDN
FE -> U : Audio playback (FR-2.31)

U -> FE : Click "Save to Library" (FR-2.35)
FE -> GW : POST /api/v1/tracks/{id}/save
GW -> DB : Update track.saved = true
GW --> FE : 200 OK

@enduml
```

---

## 3️⃣ Navigation Model

### Explanation

The **Navigation Model** defines how users navigate through the Aurabeat web application. Following UWE methodology, it uses:

- **Navigation Classes** (represented as nodes) — Each page or view the user can visit.
- **Navigation Links** — Direct navigational connections between pages.
- **Process Classes** — Actions that trigger server-side processing (login, generate, pay).
- **Access Primitives** — Role-based guards controlling access (User, Admin, Developer).

The layout follows SRS §4.1.1: a persistent **Sidebar** provides top-level navigation to all major sections. A persistent **Top Bar** contains global search. A persistent **Audio Player Bar** sits at the bottom.

Two navigation spaces are modeled: the **User Space** (for all registered users) and the **Admin Space** (for administrator roles only).

### PlantUML Navigation Diagram

```plantuml
@startuml Aurabeat_Navigation_Model
!theme plain
skinparam packageStyle rectangle
skinparam ComponentFontSize 12
skinparam NoteFontSize 10
skinparam linetype ortho

title Aurabeat — UWE Navigation Model

' ──────────── Stereotypes ────────────
' <<navigation class>> = Page/View node
' <<process class>>    = Server-side action
' <<menu>>             = Navigation menu
' <<access>>           = Role guard

' ══════════════════════════════════════
'  PUBLIC SPACE (Unauthenticated)
' ══════════════════════════════════════
package "Public Space" <<Cloud>> {
  rectangle "Landing Page\n<<navigation class>>" as LP
  rectangle "Login Page\n<<navigation class>>" as Login
  rectangle "Register Page\n<<navigation class>>" as Register
  rectangle "Password Reset\n<<navigation class>>" as PwdReset
  rectangle "Public Profile\n<<navigation class>>" as PubProfile

  rectangle "<<process class>>\nAuthenticate" as AuthProc
  rectangle "<<process class>>\nRegister User" as RegProc
  rectangle "<<process class>>\nReset Password" as PwdProc
}

LP --> Login
LP --> Register
Login --> AuthProc
Register --> RegProc
Login --> PwdReset
PwdReset --> PwdProc

' ══════════════════════════════════════
'  USER SPACE (Authenticated)
' ══════════════════════════════════════
package "User Space <<access: User>>" {

  ' ---- Persistent UI ----
  rectangle "Sidebar Menu\n<<menu>>" as Sidebar {
  }

  rectangle "Top Bar\n(Global Search)\n<<navigation class>>" as TopBar
  rectangle "Audio Player Bar\n<<navigation class>>" as PlayerBar

  ' ---- Main Pages ----
  rectangle "Home / Dashboard\n<<navigation class>>" as Home
  rectangle "Create Music\n<<navigation class>>" as CreateMusic
  rectangle "Create Speech\n<<navigation class>>" as CreateSpeech
  rectangle "Music Edit\n<<navigation class>>" as MusicEdit
  rectangle "Library\n<<navigation class>>" as Library
  rectangle "Subscribe\n<<navigation class>>" as Subscribe
  rectangle "API Platform\n<<navigation class>>" as APIPlatform
  rectangle "Notifications\n<<navigation class>>" as Notifications
  rectangle "Profile / Settings\n<<navigation class>>" as Profile
  rectangle "Invite & Earn\n<<navigation class>>" as InviteEarn
  rectangle "Search Results\n<<navigation class>>" as SearchResults

  ' ---- Sub-views ----
  rectangle "Easy Mode\n<<navigation class>>" as EasyMode
  rectangle "Custom Mode\n<<navigation class>>" as CustomMode
  rectangle "Generation Results\n<<navigation class>>" as GenResults
  rectangle "Track Detail\n<<navigation class>>" as TrackDetail
  rectangle "Playlist View\n<<navigation class>>" as PlaylistView
  rectangle "API Docs\n<<navigation class>>" as APIDocs
  rectangle "API Key Mgmt\n<<navigation class>>" as APIKeys

  ' ---- Process Classes ----
  rectangle "<<process class>>\nGenerate Music" as GenMusicProc
  rectangle "<<process class>>\nGenerate Speech" as GenSpeechProc
  rectangle "<<process class>>\nEdit Track" as EditProc
  rectangle "<<process class>>\nProcess Payment" as PayProc
  rectangle "<<process class>>\nGenerate API Key" as GenKeyProc
  rectangle "<<process class>>\nDownload Track" as DownloadProc
  rectangle "<<process class>>\nShare Track" as ShareProc
  rectangle "<<process class>>\nSave to Library" as SaveProc
}

' ---- Auth transition ----
AuthProc --> Home : success
RegProc --> Home : success\n(+50 Gold)
PwdProc --> Login : reset link sent

' ---- Sidebar Navigation ----
Sidebar --> Home
Sidebar --> CreateMusic
Sidebar --> CreateSpeech
Sidebar --> MusicEdit
Sidebar --> Library
Sidebar --> Subscribe
Sidebar --> APIPlatform
Sidebar --> Notifications
Sidebar --> Profile
Sidebar --> InviteEarn

' ---- Top Bar ----
TopBar --> SearchResults : search query

' ---- Create Music Flow ----
CreateMusic --> EasyMode
CreateMusic --> CustomMode
EasyMode --> GenMusicProc : Click "Create"
CustomMode --> GenMusicProc : Click "Create"
GenMusicProc --> GenResults : 2 variations generated

' ---- Generation Results Actions ----
GenResults --> DownloadProc : Download
GenResults --> SaveProc : Save to Library
GenResults --> ShareProc : Share
GenResults --> MusicEdit : Edit
GenResults --> TrackDetail : View detail

' ---- Speech Flow ----
CreateSpeech --> GenSpeechProc : Click "Generate"
GenSpeechProc --> GenResults : Speech audio ready

' ---- Library Flow ----
Library --> TrackDetail : select track
Library --> PlaylistView : select playlist
TrackDetail --> MusicEdit : Edit
TrackDetail --> DownloadProc : Download
TrackDetail --> ShareProc : Share
PlaylistView --> TrackDetail : select track

' ---- Subscription Flow ----
Subscribe --> PayProc : Select plan

' ---- API Platform ----
APIPlatform --> APIDocs
APIPlatform --> APIKeys
APIKeys --> GenKeyProc : Create key

' ── Player Bar ──
TrackDetail --> PlayerBar : Play

' ══════════════════════════════════════
'  ADMIN SPACE
' ══════════════════════════════════════
package "Admin Space <<access: Admin>>" {
  rectangle "Admin Dashboard\n<<navigation class>>" as AdminDash
  rectangle "User Management\n<<navigation class>>" as UserMgmt
  rectangle "Content Moderation\n<<navigation class>>" as ContentMod
  rectangle "Analytics\n<<navigation class>>" as Analytics
  rectangle "Platform Config\n<<navigation class>>" as PlatformConfig

  rectangle "<<process class>>\nBan/Unban User" as BanProc
  rectangle "<<process class>>\nRemove Content" as RemoveProc
  rectangle "<<process class>>\nUpdate Config" as ConfigProc
}

AdminDash --> UserMgmt
AdminDash --> ContentMod
AdminDash --> Analytics
AdminDash --> PlatformConfig

UserMgmt --> BanProc
ContentMod --> RemoveProc
PlatformConfig --> ConfigProc

@enduml
```

---

## 4️⃣ Presentation Model

### Explanation

The **Presentation Model** describes the user interface structure of each major page in terms of UI components, user interactions, and data bindings to the Content Model. Following UWE, each page is represented as a **Presentation Class** composed of **UI Components** with their interaction events and connected backend entities.

The layout follows the 3-panel structure defined in SRS §4.1.1:
- **Sidebar** (persistent left) — navigation + user info + Gold balance
- **Main Content Panel** (center) — page-specific content
- **Results/Preview Panel** (right) — generation output (on creation pages)
- **Top Bar** (top) — global search
- **Audio Player Bar** (bottom) — persistent track playback

### PlantUML Presentation Model — UI Component Diagram

```plantuml
@startuml Aurabeat_Presentation_Model
!theme plain
skinparam packageStyle rectangle
skinparam ComponentFontSize 11
skinparam NoteFontSize 9
skinparam linetype ortho

title Aurabeat — UWE Presentation Model

' ══════════════════════════════════════
'  GLOBAL PERSISTENT COMPONENTS
' ══════════════════════════════════════
package "<<presentation class>> Application Shell" as Shell {

  package "<<presentation class>> Top Bar" as TopBarUI {
    component "SearchInput\n<<text input>>" as SearchInput
    component "AutocompleteSuggestions\n<<dropdown>>" as Autocomplete
  }

  package "<<presentation class>> Sidebar" as SidebarUI {
    component "UserAvatar\n<<image>>" as Avatar
    component "DisplayName\n<<text>>" as DispName
    component "SubscriptionBadge\n<<badge>>" as SubBadge
    component "GoldBalance\n<<text>>" as GoldBal
    component "NavigationLinks\n<<menu>>" as NavLinks
    component "GoPremierBanner\n<<CTA button>>" as UpgradeCTA
    component "LanguageSelector\n<<dropdown>>" as LangSelect
    component "SocialLinks\n<<link group>>" as SocialLinks
  }

  package "<<presentation class>> Audio Player Bar" as PlayerBarUI {
    component "TrackTitle\n<<text>>" as PBTitle
    component "Waveform\n<<visualization>>" as PBWave
    component "PlayPauseBtn\n<<button>>" as PlayPause
    component "ProgressSlider\n<<range>>" as ProgressSlider
    component "VolumeControl\n<<range>>" as VolumeCtrl
    component "TimeDisplay\n<<text>>" as TimeDisp
  }
}

' ══════════════════════════════════════
'  HOME / DASHBOARD PAGE
' ══════════════════════════════════════
package "<<presentation class>> Home Page" as HomePage {
  component "WelcomeBanner\n<<text>>" as Welcome
  component "QuickCreateBtn\n<<CTA button>>" as QuickCreate
  component "RecentTracksList\n<<data list>>" as RecentTracks
  component "CreditsOverview\n<<info card>>" as CreditsCard
  component "UsageSummary\n<<chart>>" as UsageChart
}

note right of HomePage
  **Data Bindings:**
  RecentTracks → Track[]
  CreditsCard → User.goldBalance
  UsageChart → CreditTransaction[]
  **User Actions:**
  • Click QuickCreate → Navigate to Create Music
  • Click track item → Navigate to Track Detail
end note

' ══════════════════════════════════════
'  CREATE MUSIC PAGE
' ══════════════════════════════════════
package "<<presentation class>> Create Music Page" as CreateMusicPage {

  package "<<presentation class>> Mode Selector" as ModeSelector {
    component "EasyModeTab\n<<tab>>" as EasyTab
    component "CustomModeTab\n<<tab>>" as CustomTab
    component "ModelVersionSelector\n<<dropdown>>" as ModelVer
  }

  package "<<presentation class>> Creation Panel (Left)" as CreationPanel {

    package "<<presentation class>> Lyrics Section" as LyricsSection {
      component "LyricsTextarea\n<<textarea>>\n[max 3000 chars]" as LyricsInput
      component "InstrumentalToggle\n<<toggle switch>>" as InstToggle
      component "OptimizeLyricsBtn\n<<button>>" as OptimizeBtn
      component "GenerateLyricsBtn\n<<button>>" as GenLyricsBtn
    }

    package "<<presentation class>> Style Section" as StyleSection {
      component "StyleDescriptionInput\n<<textarea>>" as StyleInput
      component "StyleTagChips\n<<chip group>>\n(pill design, accent border)" as StyleChips
      component "RefreshTagsBtn\n<<icon button>> 🔄" as RefreshTags
    }

    package "<<presentation class>> Vocal Section" as VocalSection {
      component "VocalGenderSelector\n<<radio group>>\n[Female | Male]" as GenderSelect
      component "VocalTonePresets\n<<chip group>>" as TonePresets
    }

    package "<<presentation class>> Reference Section" as RefSection {
      component "ReferenceAudioUpload\n<<file upload>>\n[MP3, WAV, FLAC; max 20MB]" as RefUpload
      component "VocalSampleTab\n<<tab>>" as VocalTab
      component "MelodyIdeasTab\n<<tab>>" as MelodyTab
      component "RecordMelodyBtn\n<<button>> 🎙️" as RecordBtn
    }

    component "SongTitleInput\n<<text input>>\n[max 100 chars]" as TitleInput
    component "CreateButton\n<<CTA button>>\n(gradient purple, music-note icon)" as CreateBtn
  }

  package "<<presentation class>> Results Panel (Right)" as ResultsPanel {
    component "NoDataYetState\n<<illustration>>\n(music note + muted text)" as NoData
    component "ProgressIndicator\n<<progress bar>>\n+ estimated time" as ProgressBar

    package "<<presentation class>> Generated Track Card" as TrackCard {
      component "TrackTitle\n<<text>>" as TCTitle
      component "Duration\n<<text>>" as TCDuration
      component "WaveformViz\n<<visualization>>" as TCWaveform
      component "PlayPauseBtn\n<<button>>" as TCPlay
      component "DownloadBtn\n<<dropdown>>\n[MP3 | WAV | FLAC]" as TCDownload
      component "SaveToLibraryBtn\n<<button>>" as TCSave
      component "RegenerateBtn\n<<button>>" as TCRegenerate
      component "ShareBtn\n<<button>>" as TCShare
    }
  }
}

note right of CreateMusicPage
  **Data Bindings:**
  LyricsInput → Track.lyrics
  StyleChips → StyleTag[]
  GenderSelect → Track.vocalGender
  TitleInput → Track.title
  RefUpload → ReferenceAudio
  TrackCard → Track
  ProgressBar → GenerationJob.progressPercent
  **User Actions:**
  • Toggle Easy/Custom mode
  • Enter lyrics / Toggle instrumental
  • Click Optimize / Generate Lyrics (AI)
  • Select style tags / Refresh tags
  • Select vocal gender & tone
  • Upload reference audio / Record melody
  • Enter song title
  • Click Create → Submit GenerationJob
  • Play / Download / Save / Regenerate / Share
end note

' ══════════════════════════════════════
'  CREATE SPEECH PAGE
' ══════════════════════════════════════
package "<<presentation class>> Create Speech Page" as SpeechPage {
  component "TextInput\n<<textarea>>\n[max 5000 chars]" as SpeechInput
  component "VoicePresetSelector\n<<grid/dropdown>>\n[20+ voices]" as VoiceSelect
  component "SpeedSlider\n<<range>>\n[0.5x – 2.0x]" as SpeedSlider
  component "PitchSlider\n<<range>>" as PitchSlider
  component "EmphasisControl\n<<range>>" as EmphasisCtrl
  component "SSMLToggle\n<<toggle>>" as SSMLToggle
  component "GenerateSpeechBtn\n<<CTA button>>" as GenSpeechBtn
  component "SpeechPreviewPlayer\n<<audio player>>" as SpeechPlayer
  component "DownloadSpeechBtn\n<<dropdown>>\n[MP3 | WAV]" as DlSpeech
}

note right of SpeechPage
  **Data Bindings:**
  TextInput → speech text input
  VoiceSelect → VoicePreset
  SpeechPlayer → generated audio file
  **User Actions:**
  • Enter text / Toggle SSML
  • Select voice preset
  • Adjust speed, pitch, emphasis
  • Click Generate → Submit speech GenerationJob
  • Preview & download
end note

' ══════════════════════════════════════
'  MUSIC EDIT PAGE
' ══════════════════════════════════════
package "<<presentation class>> Music Edit Page" as EditPage {
  component "WaveformEditor\n<<interactive canvas>>\n(zoom, select regions)" as WaveEditor
  component "OperationToolbar\n<<toolbar>>" as OpToolbar
  component "ExtendBtn\n<<button>>" as ExtendBtn
  component "ShortenBtn\n<<button>>" as ShortenBtn
  component "RemixBtn\n<<button>>" as RemixBtn
  component "StemSeparationBtn\n<<button>>" as StemBtn
  component "TempoChangeSlider\n<<range>>" as TempoSlider
  component "KeyChangeSelector\n<<dropdown>>" as KeySelect
  component "FadeControls\n<<button group>>" as FadeCtrl
  component "LoopBtn\n<<button>>" as LoopBtn
  component "MergeBtn\n<<button>>" as MergeBtn
  component "UndoRedoButtons\n<<button group>>\n[up to 20 ops]" as UndoRedo
  component "SaveEditBtn\n<<CTA button>>" as SaveEdit
}

note right of EditPage
  **Data Bindings:**
  WaveformEditor → Track audio file
  Operations → GenerationJob (deduct Gold)
  **User Actions:**
  • Select region on waveform
  • Apply editing operation (extend, shorten, remix, etc.)
  • Adjust tempo / key / fade
  • Undo / Redo (up to 20 ops)
  • Save edited track → Update Track
end note

' ══════════════════════════════════════
'  LIBRARY PAGE
' ══════════════════════════════════════
package "<<presentation class>> Library Page" as LibraryPage {
  component "ViewToggle\n<<toggle>>\n[List | Grid]" as ViewToggle
  component "SearchBar\n<<text input>>" as LibSearch
  component "FilterPanel\n<<filter group>>\n[genre, date, duration, type]" as Filters
  component "SortSelector\n<<dropdown>>\n[date, title A-Z, duration]" as SortSelect
  component "TrackListGrid\n<<data list / grid>>" as TrackGrid
  component "BatchSelectCheckbox\n<<checkbox>>" as BatchSelect
  component "BatchActions\n<<button group>>\n[download, delete, add to playlist]" as BatchActions
  component "PlaylistSidebar\n<<side panel>>" as PlaylistPanel
  component "TrashFolder\n<<link>>" as TrashLink
}

note right of LibraryPage
  **Data Bindings:**
  TrackGrid → Track[]
  Filters → Track.genre, Track.createdAt, Track.durationSeconds
  PlaylistPanel → Playlist[]
  **User Actions:**
  • Toggle list/grid view
  • Search by title
  • Filter by genre/date/duration/type
  • Sort by date/title/duration
  • Select multiple tracks → batch download/delete/playlist
  • Click track → Track Detail
  • Manage playlists → Create/delete/reorder
end note

' ══════════════════════════════════════
'  SUBSCRIBE PAGE
' ══════════════════════════════════════
package "<<presentation class>> Subscribe Page" as SubPage {
  component "PlanComparisonTable\n<<data table>>" as PlanTable
  component "BillingToggle\n<<toggle>>\n[Monthly | Annual (20% off)]" as BillingToggle
  component "CurrentPlanBadge\n<<badge>>" as CurPlan
  component "SelectPlanBtn\n<<CTA button>>" as SelectPlan
  component "GoldTopUpSection\n<<card>>" as TopUp
  component "PaymentForm\n<<form>>\n(Stripe Elements)" as PayForm
}

note right of SubPage
  **Data Bindings:**
  PlanTable → SubscriptionPlan enum
  CurrentPlan → Subscription
  PaymentForm → Stripe API
  **User Actions:**
  • Compare plans
  • Toggle monthly/annual
  • Select plan → Payment form
  • Purchase Gold top-ups
end note

' ══════════════════════════════════════
'  API PLATFORM PAGE
' ══════════════════════════════════════
package "<<presentation class>> API Platform Page" as APIPage {
  component "APIDocViewer\n<<embedded doc>>\n(Swagger/OpenAPI)" as APIDocs
  component "APIKeyList\n<<data table>>" as APIKeyList
  component "CreateKeyBtn\n<<button>>" as CreateKeyBtn
  component "UsageStats\n<<chart>>" as APIUsage
  component "SDKExamples\n<<code block>>\n[JS, Python, cURL]" as SDKExamples
  component "WebhookConfig\n<<form>>" as WebhookForm
  component "RateLimitInfo\n<<info card>>" as RateInfo
}

note right of APIPage
  **Data Bindings:**
  APIKeyList → APIKey[]
  UsageStats → API usage metrics
  RateInfo → Subscription tier limits
  **User Actions:**
  • Browse API docs
  • Create / revoke API keys
  • View usage statistics
  • Configure webhooks
  • Copy SDK examples
end note

' ══════════════════════════════════════
'  NOTIFICATIONS PAGE
' ══════════════════════════════════════
package "<<presentation class>> Notifications Page" as NotifPage {
  component "NotificationList\n<<data list>>" as NotifList
  component "UnreadBadge\n<<badge>>" as UnreadBadge
  component "MarkReadBtn\n<<button>>" as MarkRead
  component "DeleteNotifBtn\n<<button>>" as DeleteNotif
  component "PreferencesForm\n<<form>>" as NotifPrefs
}

note right of NotifPage
  **Data Bindings:**
  NotificationList → Notification[]
  UnreadBadge → unread count
  PreferencesForm → User notification settings
  **User Actions:**
  • View notifications
  • Mark as read / Delete
  • Configure notification preferences
end note

' ══════════════════════════════════════
'  PROFILE / SETTINGS PAGE
' ══════════════════════════════════════
package "<<presentation class>> Profile Page" as ProfilePage {
  component "AvatarUpload\n<<file upload>>" as AvUpload
  component "DisplayNameInput\n<<text input>>" as DNInput
  component "EmailDisplay\n<<text>>" as EmailDisp
  component "SubscriptionInfo\n<<info card>>" as SubInfo
  component "GoldBalanceDisplay\n<<text>>" as GoldDisp
  component "ChangePasswordForm\n<<form>>" as ChangePwd
  component "DeleteAccountBtn\n<<danger button>>" as DeleteAcct
  component "NotifPrefsSection\n<<form>>" as ProfNotifPrefs
}

note right of ProfilePage
  **Data Bindings:**
  AvatarUpload → User.avatarUrl
  DisplayNameInput → User.displayName
  SubscriptionInfo → Subscription
  GoldBalance → User.goldBalance
  **User Actions:**
  • Upload/change avatar
  • Edit display name
  • Change password
  • Delete account (30-day grace)
  • Configure notification preferences
end note

' ══════════════════════════════════════
'  ADMIN DASHBOARD
' ══════════════════════════════════════
package "<<presentation class>> Admin Dashboard" as AdminPage {
  component "ActiveUsersChart\n<<chart>>" as ActiveUsers
  component "TracksGeneratedChart\n<<chart>>" as TracksChart
  component "RevenueChart\n<<chart>>" as RevenueChart
  component "APIUsageChart\n<<chart>>" as AdminAPIUsage
  component "UserTable\n<<data table>>" as UserTable
  component "UserActions\n<<button group>>\n[adjust sub, issue Gold, ban]" as UserActions
  component "FlaggedContentList\n<<data list>>" as FlaggedList
  component "ContentActions\n<<button group>>\n[remove, approve]" as ContentActions
  component "ConfigPanel\n<<form>>\n[plans, costs, tags, presets]" as ConfigPanel
  component "AuditLog\n<<data table>>" as AuditLog
}

note right of AdminPage
  **Data Bindings:**
  Charts → Analytics aggregations
  UserTable → User[]
  FlaggedList → flagged Track[]
  ConfigPanel → StyleTag[], VoicePreset[], SubscriptionPlan config
  AuditLog → Admin action log entries
  **User Actions (Admin only):**
  • View/manage users (ban, credits, subscription)
  • Moderate flagged content
  • View analytics dashboards
  • Configure platform settings
  • Review audit trail
end note

@enduml
```

### Page Composition Summary Table

| Page | Key UI Components | Primary User Actions | Content Model Bindings |
|------|------------------|---------------------|----------------------|
| **Home** | Welcome banner, Quick Create CTA, Recent Tracks, Credits overview | Navigate to Create, View track detail | `User`, `Track[]`, `CreditTransaction[]` |
| **Create Music** | Mode tabs, Lyrics textarea, Style chips, Vocal selector, Ref upload, Title input, Create CTA, Results panel | Configure & generate music, Play/Download/Save results | `Track`, `GenerationJob`, `StyleTag[]`, `ReferenceAudio`, `VoicePreset` |
| **Create Speech** | Text area, Voice selector, Speed/Pitch/Emphasis sliders, SSML toggle | Generate speech, Preview, Download | `VoicePreset`, `GenerationJob` |
| **Music Edit** | Waveform editor, Operation toolbar, Tempo/Key controls, Undo/Redo | Apply edit operations, Save | `Track`, `GenerationJob` |
| **Library** | View toggle, Search, Filters, Sort, Track list/grid, Batch actions, Playlists | Browse, Search, Filter, Sort, Batch ops, Manage playlists | `Track[]`, `Playlist[]` |
| **Subscribe** | Plan comparison table, Billing toggle, Payment form, Gold top-up | Compare plans, Subscribe/Upgrade, Buy Gold | `Subscription`, `CreditTransaction` |
| **API Platform** | API docs viewer, Key table, Usage stats, SDK examples, Webhook config | Manage keys, Browse docs, Configure webhooks | `APIKey[]` |
| **Notifications** | Notification list, Unread badge, Preferences form | Read/Delete notifications, Configure preferences | `Notification[]` |
| **Profile** | Avatar upload, Name input, Subscription info, Change password, Delete account | Edit profile, Change password, Delete account | `User`, `Subscription` |
| **Admin Dashboard** | Analytics charts, User table, Flagged content, Config panel, Audit log | Manage users/content, View analytics, Configure platform | `User[]`, `Track[]`, `StyleTag[]`, `VoicePreset[]` |

---

### Assumptions Made

> [!NOTE]
> The following logical inferences were made where the SRS was not fully explicit:
> 1. **ReferenceAudio** was modeled as a separate entity (not embedded in Track) since uploads guide generation but are reusable.
> 2. **StyleTag** and **VoicePreset** were modeled as managed entities since the Admin panel can configure them (FR-12.5).
> 3. **TrackVersion** is modeled as a composition within Track — versions cannot exist independently.
> 4. The **Home/Dashboard** page is inferred as the landing page after login, showing recent tracks and account summary, consistent with typical SaaS patterns and the SRS sidebar reference to "Home".
> 5. The **Trash** functionality (FR-5.10) is modeled as a filter view within Library rather than a separate navigation node.
> 6. **Notification** entity attributes (title, message, isRead) are inferred from FR-8.1–8.5.

---

**— End of UWE Modeling Artifacts —**

# Spotify Explorer - Developer Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Technology Stack](#technology-stack)
4. [Project Structure](#project-structure)
5. [Authentication Flow](#authentication-flow)
6. [Services](#services)
7. [Components](#components)
8. [Data Models](#data-models)
9. [Routing](#routing)
10. [State Management](#state-management)
11. [API Integration](#api-integration)
12. [Security](#security)
13. [Build and Deployment](#build-and-deployment)
14. [Development Guide](#development-guide)

---

## Project Overview

**Spotify Explorer** is a modern Angular 19 web application that provides a comprehensive interface for Spotify API integration. Users can authenticate with Spotify, explore their music library, discover new content, and generate custom music mixes from their favorite artists and playlists.

### Key Features

- **Secure Authentication**: OAuth 2.0 PKCE flow for secure Spotify login
- **User Statistics**: View top tracks, artists, and recently played music
- **Library Management**: Browse and manage followed artists, saved albums, and playlists
- **Music Discovery**: Search for tracks, artists, albums, and playlists
- **New Releases**: Browse the latest album releases
- **Mix Generator**: Create custom playlists from followed artists and playlists
- **Playlist Creation**: Save generated mixes directly to Spotify

### Project Stats

- **Framework**: Angular 19.2.0
- **Language**: TypeScript 5.7.2
- **UI Framework**: Bootstrap 5.3.5
- **Total Files**: ~69 TypeScript/template/style files
- **Architecture**: Standalone components with service-based architecture
- **Components**: 11 main components
- **Services**: 8 specialized services

---

## Architecture

The application follows a **clean, layered architecture** with clear separation of concerns:

```
┌──────────────────────────────────────────┐
│         Components (UI Layer)            │
│  - Home, Search, Stats, Mix Generator    │
│  - Library, New Releases, Callback       │
└──────────────────┬───────────────────────┘
                   │
┌──────────────────▼───────────────────────┐
│    SpotifyService (Facade Pattern)       │
│    - Single entry point for all API ops  │
└──────────────────┬───────────────────────┘
                   │
    ┌──────────────┼──────────────┐
    │              │              │
┌───▼──────┐  ┌───▼──────┐  ┌───▼──────────┐
│ Auth     │  │ User     │  │ Browse       │
│ Service  │  │ Service  │  │ Service      │
└──────────┘  └──────────┘  └───┬──────────┘
                                 │
                   ┌─────────────▼──────────┐
                   │ SpotifyLibraryService  │
                   └─────────────┬──────────┘
                                 │
              ┌──────────────────▼──────────────────┐
              │  SpotifyApiService (HTTP Layer)     │
              │  - Rate limiting & retries          │
              │  - Token refresh & error handling   │
              └──────────────────┬──────────────────┘
                                 │
                    ┌────────────┼────────────┐
                    │            │            │
              ┌─────▼─────┐  ┌──▼──────┐  ┌──▼──────┐
              │ Storage   │  │ Auth    │  │ Logger  │
              │ Service   │  │ Service │  │ Service │
              └───────────┘  └─────────┘  └─────────┘
```

### Design Patterns

- **Facade Pattern**: `SpotifyService` provides a unified interface to subsystems
- **Service Layer Pattern**: Business logic separated from UI components
- **Observer Pattern**: RxJS BehaviorSubjects for reactive state management
- **Repository Pattern**: Services abstract data access and API calls
- **Singleton Pattern**: Angular's dependency injection provides singleton services

---

## Technology Stack

### Core Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| Angular | 19.2.0 | Component-based UI framework |
| TypeScript | 5.7.2 | Type-safe language |
| Bootstrap | 5.3.5 | Responsive CSS framework |
| RxJS | 7.8.0 | Reactive programming library |
| Bootstrap Icons | 1.11.0 | Icon library (via CDN) |

### Development Tools

| Tool | Version | Purpose |
|------|---------|---------|
| Angular CLI | 19.2.8 | Build and development tooling |
| Karma | 6.4.0 | Test runner |
| Jasmine | 5.6.0 | Testing framework |
| TypeScript Compiler | 5.7.2 | Type checking and compilation |

### API & Authentication

- **Spotify Web API**: RESTful API for music data
- **OAuth 2.0 PKCE**: Secure authorization flow
- **Fetch API**: Native HTTP client (no third-party libraries)

---

## Project Structure

```
spotify-explorer/
├── src/
│   ├── app/
│   │   ├── components/              # UI Components
│   │   │   ├── callback/           # OAuth callback handler
│   │   │   ├── footer/             # Footer component
│   │   │   ├── home/               # Landing/login page
│   │   │   ├── library-explorer/   # Library browser (artists, albums, playlists)
│   │   │   ├── mix-generator/      # Custom playlist generator
│   │   │   ├── mix-generator-loader/ # Loading state for mix generation
│   │   │   ├── navbar/             # Navigation bar
│   │   │   ├── new-releases/       # Browse new releases
│   │   │   ├── search/             # Search interface
│   │   │   └── user-stats/         # User statistics (top tracks/artists)
│   │   │
│   │   ├── services/                # Business Logic Services
│   │   │   ├── spotify.service.ts           # Main facade service
│   │   │   ├── spotify-auth.service.ts      # OAuth 2.0 PKCE authentication
│   │   │   ├── spotify-api.service.ts       # Low-level HTTP client
│   │   │   ├── spotify-user.service.ts      # User profile & top items
│   │   │   ├── spotify-library.service.ts   # Playlists, artists, albums
│   │   │   ├── spotify-browse.service.ts    # Search, recommendations, releases
│   │   │   ├── spotify-storage.service.ts   # Token persistence (LocalStorage)
│   │   │   ├── logger.service.ts            # Centralized logging
│   │   │   └── index.ts                     # Barrel export file
│   │   │
│   │   ├── models/                  # TypeScript Interfaces
│   │   │   ├── spotify.models.ts   # 20+ Spotify API interfaces
│   │   │   └── track.model.ts      # Generic track interface
│   │   │
│   │   ├── app.routes.ts            # Route definitions
│   │   ├── app.config.ts            # Application configuration
│   │   ├── app.component.ts         # Root component
│   │   ├── app.component.html       # Root template
│   │   └── app.component.scss       # Root styles
│   │
│   ├── environments/                # Environment Configuration
│   │   ├── environment.ts          # Development config
│   │   └── environment.prod.ts     # Production config
│   │
│   ├── assets/                      # Static assets
│   ├── main.ts                      # Application bootstrap
│   ├── styles.scss                  # Global styles
│   └── index.html                   # HTML entry point
│
├── public/                          # Netlify deployment files
├── angular.json                     # Angular CLI configuration
├── tsconfig.json                    # TypeScript configuration
├── package.json                     # Dependencies and scripts
└── README.md                        # Project README

Total: ~69 TypeScript/template/style files
```

---

## Authentication Flow

### OAuth 2.0 PKCE Flow

The application implements the **Authorization Code Flow with Proof Key for Code Exchange (PKCE)** for secure authentication without a backend server.

#### Flow Diagram

```
User                    App                    Spotify
 │                       │                        │
 │  1. Click Login       │                        │
 ├──────────────────────>│                        │
 │                       │                        │
 │                       │  2. Generate Code      │
 │                       │     Verifier (random)  │
 │                       │     & Challenge (SHA-256)
 │                       │                        │
 │                       │  3. Redirect to        │
 │                       │     /authorize         │
 │                       ├───────────────────────>│
 │                       │                        │
 │  4. Spotify Login UI  │                        │
 │<─────────────────────────────────────────────┤
 │                       │                        │
 │  5. Grant Permission  │                        │
 ├──────────────────────────────────────────────>│
 │                       │                        │
 │  6. Redirect to /callback?code=xxx&state=yyy  │
 │<─────────────────────────────────────────────┤
 │                       │                        │
 ├──────────────────────>│                        │
 │                       │  7. Exchange code      │
 │                       │     + verifier for     │
 │                       │     access token       │
 │                       ├───────────────────────>│
 │                       │                        │
 │                       │  8. Access + Refresh   │
 │                       │     Tokens             │
 │                       │<───────────────────────┤
 │                       │                        │
 │                       │  9. Store tokens       │
 │                       │     (localStorage)     │
 │                       │                        │
 │  10. Redirect to      │                        │
 │      app              │                        │
 │<──────────────────────┤                        │
```

#### Implementation Details

**File**: `src/app/services/spotify-auth.service.ts`

**Step 1: Authorization Request**
```typescript
authorize(returnPath?: string): void {
  // Generate PKCE code verifier (64 random characters)
  const codeVerifier = this.generateRandomString(64);

  // Hash to create code challenge
  const codeChallenge = await this.generateCodeChallenge(codeVerifier);

  // Generate state parameter for CSRF protection
  const state = this.generateRandomString(16);

  // Store verifier and state for later
  this.storage.setCodeVerifier(codeVerifier);

  // Redirect to Spotify authorization
  window.location.href = authUrl;
}
```

**Step 2: Callback Handling**
```typescript
async handleCallback(): Promise<void> {
  // Extract code and state from URL
  const code = urlParams.get('code');
  const state = urlParams.get('state');

  // Validate state parameter (CSRF protection)

  // Exchange code for tokens
  const tokenResponse = await this.exchangeCodeForToken(code);

  // Store tokens
  this.storage.setAccessToken(token, expiresIn);
  this.storage.setRefreshToken(refreshToken);

  // Update auth state
  this.token$.next(token);
  this.isLoggedIn$.next(true);
}
```

**Step 3: Automatic Token Refresh**
```typescript
async ensureValidToken(): Promise<string | null> {
  const token = this.storage.getAccessToken();

  if (!token || this.storage.isTokenExpired()) {
    // Token expired, refresh it
    await this.refreshAccessToken();
    return this.storage.getAccessToken();
  }

  return token;
}
```

### Security Features

1. **PKCE Flow**: Prevents authorization code interception attacks
2. **State Parameter**: Prevents CSRF attacks
3. **Token Expiration**: 60-second safety buffer before expiration
4. **Automatic Refresh**: Seamless token renewal without user interaction
5. **Secure Storage**: Tokens stored in localStorage (cleared on logout)

---

## Services

### Service Hierarchy

All services are **injectable singletons** provided at the root level.

### 1. SpotifyService (Facade)

**File**: `src/app/services/spotify.service.ts`

**Purpose**: Main entry point for all Spotify API operations

**Key Methods** (40+ public methods):
- **Authentication**: `isLoggedIn$`, `getUserProfile()`, `logout()`
- **User Data**: `getTopTracks()`, `getTopArtists()`, `getRecentlyPlayed()`
- **Library**: `getFollowedArtists()`, `getSavedAlbums()`, `getPlaylists()`
- **Search**: `search()`, `getNewReleases()`
- **Playlists**: `createPlaylist()`, `addTracksToPlaylist()`
- **Artist Data**: `getArtistTopTracks()`, `getRelatedArtists()`, `getArtistAlbums()`
- **Management**: `followArtist()`, `unfollowArtist()`, `saveAlbum()`, `unsaveAlbum()`

**Example Usage**:
```typescript
constructor(private spotify: SpotifyService) {}

ngOnInit() {
  this.spotify.getTopTracks('short_term', 50).subscribe(tracks => {
    this.topTracks = tracks;
  });
}
```

---

### 2. SpotifyAuthService

**File**: `src/app/services/spotify-auth.service.ts`

**Purpose**: OAuth 2.0 PKCE authentication flow

**State Observables**:
- `token$: BehaviorSubject<string | null>` - Current access token
- `isLoggedIn$: BehaviorSubject<boolean>` - Login state

**Key Methods**:
- `authorize(returnPath?: string): void` - Initiate Spotify login
- `handleCallback(): Promise<void>` - Process OAuth callback
- `refreshAccessToken(): Promise<void>` - Refresh expired token
- `ensureValidToken(): Promise<string | null>` - Get valid token (auto-refresh)
- `logout(): void` - Clear auth state and tokens

**Configuration** (from `src/environments/environment.ts`):
```typescript
export const environment = {
  spotify: {
    clientId: '60206b0034b145a08d7d89b01c79898d',
    redirectUri: 'http://127.0.0.1:4200/callback',
    scopes: [
      'user-read-private',
      'user-read-email',
      'user-top-read',
      'user-read-recently-played',
      'playlist-modify-public',
      'playlist-modify-private',
      'user-library-read',
      'user-library-modify',
      'user-follow-read',
      'user-follow-modify'
    ]
  }
};
```

---

### 3. SpotifyApiService (HTTP Client)

**File**: `src/app/services/spotify-api.service.ts`

**Purpose**: Low-level HTTP client with rate limiting, retries, and error handling

**Core Method**:
```typescript
async fetchWebApi<T>(
  endpoint: string,
  method: 'GET' | 'POST' | 'PUT' | 'DELETE' = 'GET',
  body?: any,
  retries: number = 3
): Promise<T>
```

**Features**:
- ✅ Automatic Bearer token injection
- ✅ Rate limiting (429 status with Retry-After header)
- ✅ Automatic token refresh on 401 Unauthorized
- ✅ Exponential backoff for retries
- ✅ Comprehensive error parsing
- ✅ Centralized logging

**Pagination Helper**:
```typescript
async fetchAllPages<T, R extends SpotifyPagingObject<T>>(
  endpoint: string,
  limit: number = 50
): Promise<T[]>
```

**Example**:
```typescript
const tracks = await this.api.fetchWebApi<SpotifyPagingObject<Track>>(
  'me/top/tracks?limit=50&time_range=short_term'
);
```

---

### 4. SpotifyUserService

**File**: `src/app/services/spotify-user.service.ts`

**Purpose**: User profile and personalized data

**Methods**:
- `getUserProfile(): Promise<SpotifyUserProfile>` - Get current user
- `getTopTracks(timeRange, limit): Promise<Track[]>` - Top tracks (short/medium/long term)
- `getTopArtists(timeRange, limit): Promise<Artist[]>` - Top artists
- `getRecentlyPlayed(limit): Promise<Track[]>` - Recently played
- `createPlaylist(name, description): Promise<Playlist>` - Create playlist
- `addTracksToPlaylist(playlistId, uris): Promise<void>` - Add tracks

---

### 5. SpotifyLibraryService

**File**: `src/app/services/spotify-library.service.ts`

**Purpose**: User library management (playlists, artists, albums)

**Methods**:
- `getPlaylists(): Promise<Playlist[]>` - All user playlists
- `getPlaylistTracks(playlistId): Promise<Track[]>` - Tracks in playlist
- `getFollowedArtists(): Promise<Artist[]>` - Followed artists
- `getSavedAlbums(): Promise<Album[]>` - Saved albums
- `getArtistAlbums(artistId, limit): Promise<Album[]>` - Artist's albums
- `followArtist(artistId): Promise<void>` - Follow artist
- `unfollowArtist(artistId): Promise<void>` - Unfollow artist
- `saveAlbum(albumId): Promise<void>` - Save album
- `unsaveAlbum(albumId): Promise<void>` - Remove saved album
- `followPlaylist(playlistId): Promise<void>` - Follow playlist
- `unfollowPlaylist(playlistId): Promise<void>` - Unfollow playlist

---

### 6. SpotifyBrowseService

**File**: `src/app/services/spotify-browse.service.ts`

**Purpose**: Music discovery and search

**Methods**:
- `getNewReleases(limit): Promise<Album[]>` - Latest album releases
- `search(query, types, limit): Promise<SearchResponse>` - Search tracks/artists/albums/playlists
- `getRecommendations(params): Promise<Track[]>` - Get recommendations
- `getRelatedArtists(artistId): Promise<Artist[]>` - Related artists
- `getArtistTopTracks(artistId, market): Promise<Track[]>` - Artist's top tracks

---

### 7. SpotifyStorageService

**File**: `src/app/services/spotify-storage.service.ts`

**Purpose**: LocalStorage wrapper for token persistence

**Methods**:
- `setAccessToken(token, expiresIn): void` - Store access token with expiration
- `getAccessToken(): string | null` - Retrieve access token
- `setRefreshToken(token): void` - Store refresh token
- `getRefreshToken(): string | null` - Retrieve refresh token
- `isTokenExpired(): boolean` - Check if token expired (60s buffer)
- `setCodeVerifier(verifier): void` - Store PKCE code verifier
- `getCodeVerifier(): string | null` - Retrieve code verifier
- `clearAll(): void` - Clear all stored data

**Storage Keys**:
- `spotify_access_token` - Access token
- `spotify_refresh_token` - Refresh token
- `spotify_token_expiration` - Token expiration timestamp
- `spotify_code_verifier` - PKCE code verifier

---

### 8. LoggerService

**File**: `src/app/services/logger.service.ts`

**Purpose**: Centralized logging with environment awareness

**Methods**:
- `log(message, ...args): void` - Standard log
- `warn(message, ...args): void` - Warning log
- `error(message, ...args): void` - Error log
- `debug(message, ...args): void` - Debug log
- `group(label): void` - Start log group
- `groupEnd(): void` - End log group

**Features**:
- Automatic `[Spotify Explorer]` prefix
- Production mode suppresses dev logs
- Colorized console output

---

## Components

### Component Architecture

All components are **standalone** (no NgModule required) and follow Angular best practices:
- Implement `OnInit` for initialization
- Implement `OnDestroy` for cleanup
- Use `takeUntil(destroy$)` pattern for subscription management
- Inject services via constructor
- Use reactive programming with RxJS

---

### 1. HomeComponent

**File**: `src/app/components/home/home.component.ts`
**Route**: `/`
**Purpose**: Landing page with login/logout functionality

**Features**:
- Login button for unauthenticated users
- Welcome message for authenticated users
- Navigation to Mix Generator
- Reactive auth state subscription

**Template Highlights**:
```html
<div *ngIf="isLoggedIn$ | async; else loginPrompt">
  <h2>Welcome to Spotify Explorer!</h2>
  <button (click)="navigateToMixGenerator()">Go to Mix Generator</button>
</div>

<ng-template #loginPrompt>
  <button (click)="login()">Login with Spotify</button>
</ng-template>
```

---

### 2. CallbackComponent

**File**: `src/app/components/callback/callback.component.ts`
**Route**: `/callback`
**Purpose**: OAuth 2.0 callback handler

**Flow**:
1. Extract `code` and `state` from URL params
2. Validate state parameter (CSRF protection)
3. Exchange code for access/refresh tokens
4. Store tokens in LocalStorage
5. Update auth state
6. Redirect to originally requested path or home

**Error Handling**:
- Missing code/state parameters
- State mismatch (CSRF attack attempt)
- Token exchange failures

---

### 3. NavbarComponent

**File**: `src/app/components/navbar/navbar.component.ts`
**Purpose**: Navigation bar with auth state

**Features**:
- Dynamic navigation links
- Login/logout buttons based on auth state
- User profile display when logged in
- Responsive Bootstrap navbar

**Navigation Links**:
- Home (`/`)
- Search (`/search`)
- Stats (`/stats`)
- New Releases (`/new-releases`)
- Mix Generator (`/mix-generator`)
- Library (`/library`)

---

### 4. SearchComponent

**File**: `src/app/components/search/search.component.ts`
**Route**: `/search`
**Purpose**: Multi-type search interface

**Features**:
- Search for tracks, artists, albums, playlists
- Real-time search query input
- Filter results by type
- Display results with artwork and metadata
- Error handling for empty results

**Search Types**:
```typescript
searchTypes = ['track', 'artist', 'album', 'playlist'];
```

**Template**:
```html
<input [(ngModel)]="query" (input)="search()" placeholder="Search...">
<div *ngIf="results">
  <div *ngFor="let track of results.tracks?.items">
    <!-- Track display -->
  </div>
  <div *ngFor="let artist of results.artists?.items">
    <!-- Artist display -->
  </div>
</div>
```

---

### 5. UserStatsComponent

**File**: `src/app/components/user-stats/user-stats.component.ts`
**Route**: `/stats`
**Purpose**: Display user's music statistics

**Features**:
- **Top Tracks**: Customizable time range (short/medium/long term)
- **Top Artists**: With popularity metrics
- **Recently Played**: With timestamps
- Loading states
- Error handling

**Time Ranges**:
- `short_term`: Last 4 weeks
- `medium_term`: Last 6 months
- `long_term`: All time

**Template Example**:
```html
<select [(ngModel)]="timeRange" (change)="loadTopTracks()">
  <option value="short_term">Last 4 Weeks</option>
  <option value="medium_term">Last 6 Months</option>
  <option value="long_term">All Time</option>
</select>

<div *ngFor="let track of topTracks; let i = index">
  {{ i + 1 }}. {{ track.name }} - {{ track.artists[0].name }}
</div>
```

---

### 6. NewReleasesComponent

**File**: `src/app/components/new-releases/new-releases.component.ts`
**Route**: `/new-releases`
**Purpose**: Browse new album releases

**Features**:
- Display new releases with album artwork
- Paginated results
- Loading state
- Error handling

---

### 7. LibraryExplorerComponent

**File**: `src/app/components/library-explorer/library-explorer.component.ts`
**Route**: `/library`
**Purpose**: Browse and manage user's library

**Features**:
- **Three Tabs**:
  1. **Followed Artists**: View and unfollow artists
  2. **Saved Albums**: View and unsave albums
  3. **Playlists**: View and unfollow playlists
- **Search/Filter**: Across all tabs
- **Sorting**: By name, popularity, date, etc.
- **Confirmation Dialogs**: For destructive actions (unfollow/unsave)
- **Real-time Feedback**: Success/error messages

**Template Structure**:
```html
<ul class="nav nav-tabs">
  <li><a (click)="activeTab = 'artists'">Followed Artists</a></li>
  <li><a (click)="activeTab = 'albums'">Saved Albums</a></li>
  <li><a (click)="activeTab = 'playlists'">Playlists</a></li>
</ul>

<div *ngIf="activeTab === 'artists'">
  <input [(ngModel)]="searchQuery" placeholder="Search artists...">
  <div *ngFor="let artist of filteredArtists">
    <button (click)="unfollowArtist(artist.id)">Unfollow</button>
  </div>
</div>
```

**Key Methods**:
- `unfollowArtist(artistId)`: Unfollow artist with confirmation
- `unsaveAlbum(albumId)`: Remove album with confirmation
- `unfollowPlaylist(playlistId)`: Unfollow playlist with confirmation
- `filterItems()`: Client-side filtering
- `sortItems()`: Client-side sorting

---

### 8. MixGeneratorComponent (Most Complex)

**File**: `src/app/components/mix-generator/mix-generator.component.ts`
**Route**: `/mix-generator`
**Purpose**: Generate custom playlists from various sources

**Features**:

#### **Four Generation Modes**:

1. **Followed Artists Only** (`followedOnly`)
   - Generate mix from only followed artists
   - Fetches artist albums and top tracks

2. **Playlists + Followed Artists** (`mix`)
   - Combines tracks from both sources
   - Balanced mix of playlist tracks and artist tracks

3. **Playlists Only** (`playlistsOnly`)
   - Generate mix from user's playlists only

4. **Custom Selection** (`customSelection`)
   - User selects specific artists and playlists
   - Toggle individual sources

#### **Mix Length Options**:
- 10 tracks
- 30 tracks (default)
- 50 tracks

#### **Track Source Tracking**:
Each generated track includes metadata about its source:
```typescript
interface GeneratedTrackInfo extends SpotifyTrack {
  source: 'playlist' | 'artist_album' | 'artist_top_track' | 'top_artist_seed';
  sourceId: string;
  sourceName: string;
}
```

#### **Playlist Creation**:
- Save generated mix directly to Spotify
- Custom playlist name and description
- Automatic track URI extraction

**Component State**:
```typescript
selectedMode: 'followedOnly' | 'mix' | 'playlistsOnly' | 'customSelection';
selectedMixLength: 10 | 30 | 50;
generatedTracks: GeneratedTrackInfo[];
isGenerating: boolean;
selectedArtists: Set<string>;
selectedPlaylists: Set<string>;
```

**Key Methods**:
- `generateMix()`: Generate mix based on selected mode
- `generateFromFollowedArtists()`: Fetch tracks from followed artists
- `generateFromPlaylists()`: Fetch tracks from playlists
- `generateMixedPlaylist()`: Combine both sources
- `generateCustomSelection()`: Generate from selected sources
- `savePlaylistToSpotify()`: Create and save playlist

**Algorithm** (for `mix` mode):
1. Fetch all followed artists
2. Fetch all playlists
3. For each artist, get:
   - Recent albums (up to 3)
   - Top tracks (up to 5)
4. For each playlist, get all tracks
5. Shuffle and combine all tracks
6. Select requested number of tracks
7. Deduplicate by track ID

---

### 9. MixGeneratorLoaderComponent

**File**: `src/app/components/mix-generator-loader/mix-generator-loader.component.ts`
**Purpose**: Loading animation during mix generation

**Features**:
- Animated spinner
- Progress messages
- Used by MixGeneratorComponent during generation

---

### 10. FooterComponent

**File**: `src/app/components/footer/footer.component.ts`
**Purpose**: Application footer

**Features**:
- Credits and links
- Copyright information

---

## Data Models

**File**: `src/app/models/spotify.models.ts`

### Core Interfaces

```typescript
// Image with URL and dimensions
export interface SpotifyImage {
  url: string;
  height: number;
  width: number;
}

// Artist
export interface SpotifyArtist {
  id: string;
  name: string;
  genres: string[];
  images: SpotifyImage[];
  popularity: number;
  followers: { total: number };
  external_urls: { spotify: string };
}

// Track
export interface SpotifyTrack {
  id: string;
  name: string;
  artists: SpotifyArtist[];
  album: SpotifyAlbumSimple;
  duration_ms: number;
  preview_url: string | null;
  uri: string;
  popularity: number;
  explicit: boolean;
  external_urls: { spotify: string };
}

// Album (Full)
export interface SpotifyAlbum {
  id: string;
  name: string;
  artists: SpotifyArtist[];
  images: SpotifyImage[];
  release_date: string;
  total_tracks: number;
  tracks: SpotifyPagingObject<SpotifyTrack>;
  album_type: string;
  external_urls: { spotify: string };
}

// Album (Simplified)
export interface SpotifyAlbumSimple {
  id: string;
  name: string;
  artists: SpotifyArtist[];
  images: SpotifyImage[];
  release_date: string;
  total_tracks: number;
  album_type: string;
  external_urls: { spotify: string };
}

// Playlist
export interface SpotifyPlaylist {
  id: string;
  name: string;
  description: string;
  images: SpotifyImage[];
  owner: { display_name: string; id: string };
  tracks: { total: number };
  public: boolean;
  external_urls: { spotify: string };
}

// User Profile
export interface SpotifyUserProfile {
  id: string;
  display_name: string;
  email: string;
  images: SpotifyImage[];
  followers: { total: number };
  country: string;
  product: string;
  external_urls: { spotify: string };
}

// OAuth Token Response
export interface SpotifyTokenResponse {
  access_token: string;
  token_type: string;
  expires_in: number;
  refresh_token?: string;
  scope: string;
}

// Pagination Wrapper
export interface SpotifyPagingObject<T> {
  items: T[];
  limit: number;
  offset: number;
  total: number;
  next: string | null;
  previous: string | null;
}

// Search Results
export interface SpotifySearchResponse {
  tracks?: SpotifyPagingObject<SpotifyTrack>;
  artists?: SpotifyPagingObject<SpotifyArtist>;
  albums?: SpotifyPagingObject<SpotifyAlbumSimple>;
  playlists?: SpotifyPagingObject<SpotifyPlaylist>;
}
```

### Custom Models

**File**: `src/app/models/track.model.ts`

```typescript
// Generic track interface
export interface Track {
  id: string;
  name: string;
  artist: string;
  album: string;
  duration: number;
  uri: string;
}

// Track with source tracking (for Mix Generator)
export interface GeneratedTrackInfo extends SpotifyTrack {
  source: 'playlist' | 'artist_album' | 'artist_top_track' | 'top_artist_seed';
  sourceId: string;
  sourceName: string;
}
```

---

## Routing

**File**: `src/app/app.routes.ts`

### Route Configuration

```typescript
export const routes: Routes = [
  {
    path: '',
    component: HomeComponent,
    title: 'Home - Spotify Explorer'
  },
  {
    path: 'callback',
    component: CallbackComponent,
    title: 'Authenticating...'
  },
  {
    path: 'search',
    component: SearchComponent,
    title: 'Search - Spotify Explorer'
  },
  {
    path: 'stats',
    component: UserStatsComponent,
    title: 'Your Stats - Spotify Explorer'
  },
  {
    path: 'new-releases',
    component: NewReleasesComponent,
    title: 'New Releases - Spotify Explorer'
  },
  {
    path: 'mix-generator',
    component: MixGeneratorComponent,
    title: 'Mix Generator - Spotify Explorer'
  },
  {
    path: 'library',
    component: LibraryExplorerComponent,
    title: 'Library - Spotify Explorer'
  },
  {
    path: '**',
    redirectTo: '',
    pathMatch: 'full'
  }
];
```

### Navigation

**Programmatic Navigation**:
```typescript
constructor(private router: Router) {}

navigateToMixGenerator() {
  this.router.navigate(['/mix-generator']);
}
```

**Template Navigation**:
```html
<a routerLink="/">Home</a>
<a routerLink="/search">Search</a>
<a routerLink="/stats">Stats</a>
```

---

## State Management

### Architecture: RxJS BehaviorSubjects

The application uses **reactive state management** with RxJS BehaviorSubjects instead of a traditional state management library (NgRx, Akita, etc.).

### Global State

#### Authentication State
**Service**: `SpotifyAuthService`

```typescript
// Observables
token$: BehaviorSubject<string | null>
isLoggedIn$: BehaviorSubject<boolean>

// Component usage
constructor(private auth: SpotifyAuthService) {}

ngOnInit() {
  this.auth.isLoggedIn$.pipe(
    takeUntil(this.destroy$)
  ).subscribe(isLoggedIn => {
    this.isLoggedIn = isLoggedIn;
  });
}
```

#### User Profile State
**Service**: `SpotifyService`

```typescript
userProfile$: BehaviorSubject<SpotifyUserProfile | null>

// Component usage
this.spotify.getUserProfile().then(profile => {
  this.userProfile = profile;
});
```

### Component State

Each component manages its own local state:
- Loading flags (`isLoading: boolean`)
- Error messages (`errorMessage: string`)
- Data collections (`tracks: Track[]`)
- Search queries (`searchQuery: string`)

### Subscription Management

**Pattern**: `takeUntil(destroy$)` for automatic cleanup

```typescript
export class ExampleComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();

  ngOnInit() {
    this.spotify.isLoggedIn$
      .pipe(takeUntil(this.destroy$))
      .subscribe(isLoggedIn => {
        this.isLoggedIn = isLoggedIn;
      });
  }

  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

### State Persistence

**LocalStorage** (via `SpotifyStorageService`):
- Access token
- Refresh token
- Token expiration timestamp
- PKCE code verifier

**Session Storage**: Not used

**Cookies**: Not used

---

## API Integration

### Base Configuration

**Base URL**: `https://api.spotify.com/v1`
**Auth URL**: `https://accounts.spotify.com/api/token`
**Authorization URL**: `https://accounts.spotify.com/authorize`

### API Client Architecture

**File**: `src/app/services/spotify-api.service.ts`

**Core Method**:
```typescript
async fetchWebApi<T>(
  endpoint: string,
  method: 'GET' | 'POST' | 'PUT' | 'DELETE' = 'GET',
  body?: any,
  retries: number = 3
): Promise<T> {
  // 1. Ensure valid token
  const token = await this.auth.ensureValidToken();

  // 2. Make fetch request
  const response = await fetch(`https://api.spotify.com/v1/${endpoint}`, {
    method,
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    },
    body: body ? JSON.stringify(body) : undefined
  });

  // 3. Handle rate limiting (429)
  if (response.status === 429) {
    const retryAfter = response.headers.get('Retry-After');
    await this.delay(retryAfter * 1000);
    return this.fetchWebApi(endpoint, method, body, retries - 1);
  }

  // 4. Handle auth errors (401)
  if (response.status === 401 && retries > 0) {
    await this.auth.refreshAccessToken();
    return this.fetchWebApi(endpoint, method, body, retries - 1);
  }

  // 5. Parse and return
  return response.json();
}
```

### Common API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/me` | GET | Current user profile |
| `/me/top/tracks` | GET | User's top tracks |
| `/me/top/artists` | GET | User's top artists |
| `/me/player/recently-played` | GET | Recently played tracks |
| `/me/playlists` | GET | User's playlists |
| `/playlists/{id}/tracks` | GET | Playlist tracks |
| `/me/following?type=artist` | GET | Followed artists |
| `/me/albums` | GET | Saved albums |
| `/search` | GET | Search tracks/artists/albums/playlists |
| `/artists/{id}/top-tracks` | GET | Artist's top tracks |
| `/artists/{id}/related-artists` | GET | Related artists |
| `/artists/{id}/albums` | GET | Artist's albums |
| `/browse/new-releases` | GET | New album releases |
| `/recommendations` | GET | Track recommendations |
| `/users/{id}/playlists` | POST | Create playlist |
| `/playlists/{id}/tracks` | POST | Add tracks to playlist |
| `/me/following?type=artist&ids={ids}` | PUT | Follow artists |
| `/me/following?type=artist&ids={ids}` | DELETE | Unfollow artists |
| `/me/albums?ids={ids}` | PUT | Save albums |
| `/me/albums?ids={ids}` | DELETE | Unsave albums |
| `/playlists/{id}/followers` | PUT | Follow playlist |
| `/playlists/{id}/followers` | DELETE | Unfollow playlist |

### Rate Limiting

**Spotify API Limits**:
- **Rate Limit**: 429 status code with `Retry-After` header
- **Retry Strategy**: Exponential backoff with Retry-After header value
- **Max Retries**: 3 attempts

**Implementation**:
```typescript
if (response.status === 429) {
  const retryAfter = parseInt(response.headers.get('Retry-After') || '1');
  this.logger.warn(`Rate limited, retrying after ${retryAfter} seconds`);
  await this.delay(retryAfter * 1000);
  return this.fetchWebApi(endpoint, method, body, retries - 1);
}
```

### Error Handling

**HTTP Status Codes**:
- `200-299`: Success
- `401`: Unauthorized → Trigger token refresh
- `403`: Forbidden → Log error
- `404`: Not found → Log error
- `429`: Rate limited → Retry with backoff
- `500-599`: Server error → Retry with backoff

**Error Response Structure**:
```typescript
interface SpotifyError {
  error: {
    status: number;
    message: string;
  }
}
```

### Pagination

**Automatic Pagination Helper**:
```typescript
async fetchAllPages<T, R extends SpotifyPagingObject<T>>(
  endpoint: string,
  limit: number = 50
): Promise<T[]> {
  let allItems: T[] = [];
  let offset = 0;
  let hasMore = true;

  while (hasMore) {
    const response: R = await this.fetchWebApi(
      `${endpoint}?limit=${limit}&offset=${offset}`
    );

    allItems = allItems.concat(response.items);
    offset += limit;
    hasMore = response.next !== null;
  }

  return allItems;
}
```

**Usage**:
```typescript
const allPlaylists = await this.api.fetchAllPages<
  SpotifyPlaylist,
  SpotifyPagingObject<SpotifyPlaylist>
>('me/playlists');
```

---

## Security

### OAuth 2.0 PKCE Flow

**PKCE (Proof Key for Code Exchange)** prevents authorization code interception attacks in public clients (no client secret).

**Flow**:
1. Generate random `code_verifier` (64 characters)
2. Create `code_challenge` = SHA-256(code_verifier)
3. Send `code_challenge` to Spotify in authorization request
4. Spotify returns authorization `code`
5. Exchange `code` + `code_verifier` for access token
6. Spotify verifies SHA-256(code_verifier) matches original challenge

**Implementation** (`src/app/services/spotify-auth.service.ts`):
```typescript
private generateRandomString(length: number): string {
  const possible = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
  const values = crypto.getRandomValues(new Uint8Array(length));
  return Array.from(values)
    .map(x => possible[x % possible.length])
    .join('');
}

private async generateCodeChallenge(codeVerifier: string): Promise<string> {
  const encoder = new TextEncoder();
  const data = encoder.encode(codeVerifier);
  const digest = await crypto.subtle.digest('SHA-256', data);

  return btoa(String.fromCharCode(...new Uint8Array(digest)))
    .replace(/\+/g, '-')
    .replace(/\//g, '_')
    .replace(/=+$/, '');
}
```

### CSRF Protection

**State Parameter**:
- Random string generated before authorization
- Sent to Spotify and returned in callback
- Validated on callback to prevent CSRF attacks

```typescript
const state = this.generateRandomString(16);
localStorage.setItem('spotify_auth_state', state);

// In callback
const returnedState = urlParams.get('state');
const storedState = localStorage.getItem('spotify_auth_state');

if (returnedState !== storedState) {
  throw new Error('State mismatch - possible CSRF attack');
}
```

### Token Management

**Access Token**:
- Stored in LocalStorage
- Expires after 1 hour
- 60-second safety buffer before expiration
- Automatic refresh before API calls

**Refresh Token**:
- Stored in LocalStorage
- Used to obtain new access tokens
- No expiration (until user revokes)

**Security Considerations**:
- ⚠️ LocalStorage is vulnerable to XSS attacks
- ✅ No sensitive data beyond OAuth tokens
- ✅ Tokens cleared on logout
- ✅ HTTPS enforced in production

### API Security

**Authentication Header**:
```typescript
headers: {
  'Authorization': `Bearer ${accessToken}`
}
```

**Automatic Token Refresh**:
```typescript
async ensureValidToken(): Promise<string | null> {
  const token = this.storage.getAccessToken();

  if (!token || this.storage.isTokenExpired()) {
    await this.refreshAccessToken();
    return this.storage.getAccessToken();
  }

  return token;
}
```

**401 Unauthorized Handling**:
```typescript
if (response.status === 401 && retries > 0) {
  await this.auth.refreshAccessToken();
  return this.fetchWebApi(endpoint, method, body, retries - 1);
}
```

### Permissions (Scopes)

**Required Scopes** (from `environment.ts`):
```typescript
scopes: [
  'user-read-private',           // Read user profile
  'user-read-email',             // Read user email
  'user-top-read',               // Read top tracks/artists
  'user-read-recently-played',   // Read recently played
  'playlist-modify-public',      // Create/modify public playlists
  'playlist-modify-private',     // Create/modify private playlists
  'user-library-read',           // Read saved albums/tracks
  'user-library-modify',         // Save/unsave albums/tracks
  'user-follow-read',            // Read followed artists
  'user-follow-modify'           // Follow/unfollow artists
]
```

---

## Build and Deployment

### Development Server

**Start dev server**:
```bash
npm start
# or
ng serve
```

**Configuration**:
- URL: `http://127.0.0.1:4200`
- Port: 4200
- Auto-reload on file changes
- Source maps enabled
- No optimization

### Production Build

**Build for production**:
```bash
npm run build
# or
ng build --configuration=production
```

**Output**:
- Directory: `dist/spotify-explorer/`
- Optimizations enabled:
  - Tree shaking
  - Minification
  - Dead code elimination
  - Output hashing for cache busting

**Build Budgets** (from `angular.json`):
```json
{
  "type": "initial",
  "maximumWarning": "500kB",
  "maximumError": "1MB"
},
{
  "type": "anyComponentStyle",
  "maximumWarning": "4kB",
  "maximumError": "8kB"
}
```

### Testing

**Run unit tests**:
```bash
npm test
# or
ng test
```

**Test Configuration**:
- Runner: Karma
- Framework: Jasmine
- Browser: Chrome (Headless for CI)

### Netlify Deployment

**Netlify Configuration** (inferred from `public/` directory):
- Build command: `ng build`
- Publish directory: `dist/spotify-explorer/browser/`
- Redirects: SPA redirect for client-side routing

**Environment Variables** (to set in Netlify):
- `SPOTIFY_CLIENT_ID`: Spotify application client ID
- `SPOTIFY_REDIRECT_URI`: OAuth callback URL

**Deploy**:
```bash
# Connect to Netlify
netlify init

# Deploy
netlify deploy --prod
```

### Scripts

**From `package.json`**:
```json
{
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "watch": "ng build --watch --configuration development",
    "test": "ng test"
  }
}
```

---

## Development Guide

### Prerequisites

- **Node.js**: v18.x or higher
- **npm**: v9.x or higher
- **Angular CLI**: v19.2.8
- **Spotify Developer Account**: For client ID

### Setup

1. **Clone repository**:
```bash
git clone <repository-url>
cd spotify-explorer
```

2. **Install dependencies**:
```bash
npm install
```

3. **Configure Spotify App**:
   - Go to [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
   - Create new app
   - Add redirect URI: `http://127.0.0.1:4200/callback`
   - Copy Client ID

4. **Update environment**:
Edit `src/environments/environment.ts`:
```typescript
export const environment = {
  production: false,
  spotify: {
    clientId: 'YOUR_CLIENT_ID_HERE',
    redirectUri: 'http://127.0.0.1:4200/callback',
    scopes: [...]
  }
};
```

5. **Start dev server**:
```bash
npm start
```

6. **Open browser**:
Navigate to `http://127.0.0.1:4200`

### Project Commands

**Development**:
```bash
npm start              # Start dev server
npm run watch          # Build with file watching
```

**Build**:
```bash
npm run build          # Production build
ng build --configuration=development  # Dev build
```

**Testing**:
```bash
npm test               # Run unit tests
ng test --code-coverage  # Tests with coverage
```

**Linting**:
```bash
ng lint                # Lint code (if configured)
```

### Adding New Features

#### 1. Create Component
```bash
ng generate component components/my-feature
```

#### 2. Add Route
Edit `src/app/app.routes.ts`:
```typescript
{
  path: 'my-feature',
  component: MyFeatureComponent,
  title: 'My Feature - Spotify Explorer'
}
```

#### 3. Add Navigation Link
Edit `src/app/components/navbar/navbar.component.html`:
```html
<a routerLink="/my-feature">My Feature</a>
```

#### 4. Use Services
```typescript
export class MyFeatureComponent implements OnInit {
  constructor(private spotify: SpotifyService) {}

  ngOnInit() {
    this.spotify.getTopTracks('short_term', 20).subscribe(tracks => {
      this.tracks = tracks;
    });
  }
}
```

### Code Style Guidelines

**TypeScript**:
- Use `async/await` for asynchronous operations
- Prefer `const` over `let`
- Use meaningful variable names
- Add type annotations for all public methods
- Implement `OnInit` and `OnDestroy` interfaces

**RxJS**:
- Always unsubscribe using `takeUntil(destroy$)` pattern
- Prefer `BehaviorSubject` for state management
- Use `pipe()` for operators

**Components**:
- Keep components focused on presentation
- Delegate business logic to services
- Use `OnPush` change detection when possible
- Limit template complexity

**Services**:
- Injectable at root level
- Single responsibility principle
- Return Observables or Promises consistently
- Handle errors gracefully

### Debugging

**Enable detailed logging**:
Edit `src/app/services/logger.service.ts`:
```typescript
private isDevelopment = true; // Force enable logs
```

**Browser DevTools**:
- Network tab: Inspect API requests
- Console: View logs and errors
- Application tab: Inspect LocalStorage tokens

**Angular DevTools**:
Install [Angular DevTools](https://angular.io/guide/devtools) browser extension for component tree inspection and profiling.

### Common Issues

#### 1. "401 Unauthorized" errors
- **Cause**: Expired or invalid token
- **Solution**: Check token expiration, refresh token, or re-login

#### 2. "429 Rate Limited" errors
- **Cause**: Too many API requests
- **Solution**: Implement request throttling, respect Retry-After header

#### 3. "Callback fails with state mismatch"
- **Cause**: CSRF protection triggered
- **Solution**: Clear LocalStorage and retry login

#### 4. "Cannot read property of undefined"
- **Cause**: Data not loaded before template render
- **Solution**: Use `*ngIf` guards in templates

#### 5. "CORS errors"
- **Cause**: Incorrect API endpoint or missing credentials
- **Solution**: Ensure using correct Spotify API base URL, check Authorization header

### Contributing

1. Create feature branch: `git checkout -b feature/my-feature`
2. Make changes following code style guidelines
3. Test thoroughly
4. Commit with descriptive message: `git commit -m "Add my feature"`
5. Push to branch: `git push origin feature/my-feature`
6. Create pull request

---

## Additional Resources

### Spotify API Documentation
- [Web API Reference](https://developer.spotify.com/documentation/web-api)
- [OAuth Authorization Guide](https://developer.spotify.com/documentation/general/guides/authorization/)
- [API Rate Limits](https://developer.spotify.com/documentation/web-api/guides/rate-limits/)

### Angular Documentation
- [Angular Official Docs](https://angular.io/docs)
- [Standalone Components](https://angular.io/guide/standalone-components)
- [RxJS Guide](https://angular.io/guide/rx-library)

### TypeScript
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

### Bootstrap
- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.3/)

---

## License

[Add your license information here]

## Contact

[Add contact information here]

---

**Last Updated**: 2025-11-04
**Version**: 1.0.0
**Maintainer**: [Your name/team]

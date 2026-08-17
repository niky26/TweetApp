# TweetApp

TweetApp is an Angular 12 single-page application for user registration, authentication, profiles, tweets, likes, replies, user search, and password reset. It consumes a separate REST API and uses hash-based client-side routing.

## Features

- Register and log in with an email-based username
- Reset a forgotten password
- View all tweets or the signed-in user's tweets
- Create, update, delete, reply to, and like tweets
- Search users, view profiles, and upload an avatar
- Protect authenticated pages with an Angular route guard

## Technology

- Angular 12.2 and TypeScript 4.3
- RxJS 6.6 and Angular reactive forms
- Karma and Jasmine
- AWS CodeBuild configuration in `buildspec.yml`

Node.js 14 is configured by the current build pipeline. Node 14 or 16 provides the least friction with Angular 12.

## Run locally

```bash
npm ci
npm start
```

Open [http://localhost:4200](http://localhost:4200).

```bash
npm test          # Karma/Jasmine unit tests
npm run build     # Production build in dist/
npm run watch     # Development watch build
```

## API configuration

The three Angular services currently define this API prefix directly:

```text
http://tweetapp-env.eba-ih3pr6wj.us-east-1.elasticbeanstalk.com/api/v1.0/tweets
```

Service files:

- `src/app/services/login/login-service.service.ts`
- `src/app/services/profile/profile-service.service.ts`
- `src/app/services/tweets/tweet-service.service.ts`

Each service contains a commented local alternative:

```text
http://localhost:8080/api/v1.0/tweets
```

To use a local backend, update `baseUrl` in all three services. A future cleanup should move this URL into `environment.ts` and `environment.prod.ts`.

The backend must permit the frontend origin through its CORS configuration. If the frontend is served through HTTPS, use an HTTPS API to avoid mixed-content blocking.

## Authentication flow

1. Submit credentials to `POST /login`.
2. Request a token from `GET /jwt/authentication`.
3. Store response field `jwttoken` in local storage as `authorization`.
4. Store `loginId` and `firstName` in local storage.
5. The route guard treats the presence of `loginId` as the signed-in state.
6. Logout clears local storage.

Authenticated write requests send:

```http
Authorization: <localStorage.authorization>
```

The client does not prepend `Bearer`; the stored value must already match the backend's expected format.

## REST API endpoints

All paths are relative to the API prefix.

### Authentication and users

| Method | Endpoint | Auth | Request | Purpose |
|---|---|---|---|---|
| `POST` | `/login` | No | Login credentials | Validate credentials |
| `GET` | `/jwt/authentication` | No explicit header | None | Retrieve `{ "jwttoken": "..." }` |
| `POST` | `/register` | No | Registration object | Create a user |
| `POST` | `/{userName}/forgot` | No | `{ "password": "..." }` | Change a forgotten password |
| `GET` | `/user/search/{username}` | No explicit header | None | Fetch one user |
| `GET` | `/users/all` | No explicit token | None | Fetch all users |
| `PUT` | `/avatar` | No explicit token | Multipart form | Upload a profile image |

Login request:

```json
{
  "username": "person@example.com",
  "password": "secret"
}
```

The successful login response is expected to contain `loginId` and `firstName`.

Registration request:

```json
{
  "firstName": "First",
  "lastName": "Last",
  "loginId": "person@example.com",
  "emailId": "person@example.com",
  "contactNo": "9876543210",
  "password": "secret"
}
```

Avatar upload uses `multipart/form-data` fields `username` and `file`.

### Tweets, replies, and likes

| Method | Endpoint | Auth | Request | Purpose |
|---|---|---|---|---|
| `GET` | `/all` | Token options when available | None | Fetch all tweets |
| `GET` | `/{username}` | No explicit header | None | Fetch a user's tweets |
| `GET` | `/byTweetId/{tweetId}` | No explicit header | None | Fetch a tweet by ID |
| `POST` | `/{userName}/add` | `Authorization` | `{ "tweetText": "..." }` | Create a tweet |
| `PUT` | `/{loginId}/update/{tweetId}` | `Authorization` | Updated tweet object | Update a tweet |
| `DELETE` | `/{loginId}/delete/{tweetId}` | `Authorization` | None | Delete a tweet |
| `POST` | `/{userName}/reply/{tweetId}` | `Authorization` | `{ "comment": "..." }` | Reply to a tweet |
| `PUT` | `/{userName}/like/{tweetId}` | `Authorization` | JSON body | Like a tweet |
| `GET` | `/getLike/{tweetId}` | No explicit header | None | Fetch tweet likes |

Create tweet:

```json
{
  "tweetText": "A tweet of at most 144 characters"
}
```

Reply:

```json
{
  "comment": "Reply text"
}
```

Expected tweet shape:

```json
{
  "tweetId": "string",
  "username": "string",
  "tweetText": "string",
  "firstName": "string",
  "lastName": "string",
  "tweetDate": "string",
  "likes": [],
  "comments": [
    { "username": "string", "comment": "string" }
  ]
}
```

## Frontend routes

Hash routing is enabled, so deployed URLs use the form `/#/route`.

| Route | View | Guarded |
|---|---|---:|
| `/login` | Login | No |
| `/register` | Registration | No |
| `/forgot-password` | Password reset | No |
| `/home` | User dashboard | Yes |
| `/all-tweets` | All tweets | Yes |
| `/my-tweets` | Signed-in user's tweets | Yes |
| `/all-users` | User directory | Yes |
| `/search/:userName` | User search | No |
| `/add-tweet` | Create tweet | Yes |
| `/tweet/:tweetId` | Tweet details | Yes |
| `/profile` | User profile | Yes |

The empty route redirects to `/login`.

## Validation rules

- Username and email are required and must be matching email addresses.
- Passwords require at least six characters.
- Registration requires matching password confirmation.
- Contact number must be ten digits and begin with 6-9.
- Tweet text is required and limited to 144 characters.

## Project structure

```text
src/app/
├── model/                 # Login and tweet interfaces
├── services/
│   ├── login/             # Authentication and user API calls
│   ├── profile/           # Avatar upload
│   └── tweets/            # Tweet, reply, and like API calls
├── auth-guard.guard.ts    # Route protection
├── app-routing.module.ts  # Frontend routes
└── */                     # Feature components
```

## Implementation notes

- `getTweetCommentsById()` currently sends `POST /{tweetId.username}/add`; verify this method against the backend before treating it as a comments endpoint.
- `searchUserTweet()` sends `GET /{tweetId}`, but `UserSearchComponent` passes a username. Confirm the intended backend contract.
- CORS response headers are set by the backend. Client request headers do not replace server-side CORS configuration.
- Route authentication checks local-storage presence rather than token validity or expiry.
- The tweet service captures one token value during service initialization; write methods read the token again before sending requests.

## Deployment

`buildspec.yml` configures AWS CodeBuild with Node.js 14, installs dependencies and Angular CLI, runs `ng build`, and publishes the generated `dist` directory as the build artifact.

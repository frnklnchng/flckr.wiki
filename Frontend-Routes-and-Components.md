## Component Hierarchy
  - `Root`
    - `App`
      - `NavBar`
      - `MainComponent`
      - `Footer`

## Frontend Routes
  - `/` - Splash view
    - `Splash`
  - `/signup` - New account creation form
    - `SessionForm`
  - `/login` - User login form
    - `SessionForm`
  - `/users/:userId` - User profile
    - `UserShow`
  - `/photos/new` - Photo upload/album creation form
    - `PhotoForm`
  - `/photos/:photoId` - Single photo view
    - `PhotoShow`
  - `/photos/:photoId/edit` - Photo edit form
    - `PhotoForm`
  - `/albums/:albumId` - Single album view
    - `AlbumShow`
  - `/albums/:albumId/edit` - Album edit form
    - `AlbumForm`
  - `/users/:userId/albums` - User albums view
    - `UserAlbumShow`
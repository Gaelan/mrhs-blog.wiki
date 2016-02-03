# Software Stack
- [Ruby on Rails][]
- [Paperclip][] for files
- [Devise][] for users
  - [omniauth-google-oauth2][] for Google support. (Devise uses [Omniauth][] for its "Sign in with *" support.)
- [Pundit][] for Authorization
- [Bootstrap][] for Non-Ugliness

# Production Configuration
- App is running on [Heroku][]
- Database is Heroku Postgres
- Paperclip is configured to store files in S3.

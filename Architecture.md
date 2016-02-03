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

[Ruby on Rails]: https://rubyonrails.org
[Paperclip]: https://github.com/thoughtbot/paperclip
[Devise]: https://github.com/plataformatec/devise
[omniauth-google-oauth2]: https://github.com/zquestz/omniauth-google-oauth2
[Omniauth]: https://github.com/intridea/omniauth
[Pundit]: https://github.com/elabs/pundit
[Bootstrap]: https://getbootstrap.com
[Heroku]: https://heroku.com
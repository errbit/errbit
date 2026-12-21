# Some Tips to help you when you develop on Errbit

## Install direnv

[direnv](https://github.com/direnv/direnv) awesome tool. We recommend
install and use it for development.

## Configure HTTPS for localhost

### Install software

[mkcert](https://github.com/FiloSottile/mkcert)

```shell
brew install mkcert nss
```

### Install root cert

```shell
mkcert -install
```

### Generate certificates

```shell
mkcert errbit.lvh.me localhost 127.0.0.1 ::1
```

Rename the two generated files to `errbit.lvh.me.pem` and `errbit.lvh.me.key.pem` respectively.

### Update Procfile.dev

Uncomment `web-https` and comment `web`.

### Run

TODO

## Test GitHub OmniAuth sign-in without registering an OAuth app

Errbit's specs use `OmniAuth.config.test_mode`, which skips the real redirect and callback. To exercise the real GitHub OAuth flow in development or CI without registering a GitHub OAuth app, point Errbit at a mock GitHub provider. `config/initializers/devise.rb` already reads these variables, so no code changes are needed:

```sh
GITHUB_AUTHENTICATION=true
GITHUB_URL=https://app.mockatoo.globalunderdog.com/github
GITHUB_API_URL=https://app.mockatoo.globalunderdog.com/github/api/v3
GITHUB_CLIENT_ID=mockatoo
GITHUB_SECRET=mockatoo-secret
```

Use these values only in development and test. Never set them in production.

Google sign-in is different. `omniauth-google-oauth2` hardcodes Google's userinfo and tokeninfo URLs and checks the ID token issuer against `accounts.google.com`. To test it against a mock, subclass `OmniAuth::Strategies::GoogleOauth2`. Errbit's default `devise.rb` does not do this. The [Rails + OmniAuth example](https://github.com/mockatoo/examples/tree/main/omniauth-rails) shows the subclass.

For more, see the [Rails guide](https://mockatoo.globalunderdog.com/docs/rails).

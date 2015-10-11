Configurer rails pour l'omniauth avec [devise_token_auth](https://github.com/lynndylanhurley/devise_token_auth).

Ajouter la gem `gem 'devise_token_auth'` puis exécuter la commande `bundle install`. Une fois fait, exécuter la commande suivante pour générer l'installation.

```ruby
rails g devise_token_auth:install User auth
```

Ajouter les gems suivantes pour une identification via twitter, linkedin, facebook ou encore goole : 

```ruby
gem 'omniauth-twitter' # Configurer son app : https://apps.twitter.com/
gem 'omniauth-linkedin' # Configurer son app : https://www.linkedin.com/developer/apps
gem 'omniauth-facebook' # Configurer son app : https://developers.facebook.com/apps/
gem "omniauth-google-oauth2" # Configurer son app : https://console.developers.google.com/
```

Exécuter les commandes : 

```
bundle install
bundle exec figaro install
```

Puis dans *config/initializers/omniauth.rb*

```ruby
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :twitter, ENV['TWITTER_KEY'], ENV['TWITTER_SECRET']
  provider :linkedin, ENV['LINKEDIN_KEY'], ENV['LINKEDIN_SECRET'], :scope => 'r_basicprofile, r_emailaddress'
  provider :facebook, ENV['FACEBOOK_KEY'], ENV['FACEBOOK_SECRET']
  provider :google_oauth2, ENV["GOOGLE_KEY"], ENV["GOOGLE_SECRET"]
end
```

Renseigner dans le fichier les informations nécessaires : 

```ruby
default: &default
  LINKEDIN_KEY: 
  LINKEDIN_SECRET: 
  TWITTER_KEY: 
  TWITTER_SECRET: 
  FACEBOOK_KEY: 
  FACEBOOK_SECRET: 
  GITHUB_KEY: 
  GITHUB_SECRET: 
  GOOGLE_KEY: 
  GOOGLE_SECRET: 

development:
  <<: *default
  SERVER: 'http://localhost:3000'

test:
  <<: *default
  SERVER: 'http://localhost:3000'

production:
  <<: *default
  SERVER: 'http://test_app.herokuapp.com'
```

Finalement exécuter la migration `rake db:migrate`.
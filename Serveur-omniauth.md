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
# config/application.yml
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

Ajouter `gem 'rack-cors', :require => 'rack/cors'` au *Gemfile* afin de gérer le CORS.

Dans *config.ru*, ajouter les lignes suivantes.

```ruby
use Rack::Cors do
  allow do
    origins 'localhost:3000', '127.0.0.1:3000',
            /http:\/\/192\.168\.0\.\d{1,3}(:\d+)?/
            # regular expressions can be used here

    resource '/file/list_all/', :headers => 'x-domain-token'
    resource '/file/at/*',
        :methods => [:get, :post, :put, :delete, :options],
        :headers => 'x-domain-token',
        :expose  => ['Some-Custom-Response-Header'],
        :max_age => 600
        # headers to expose
  end

  allow do
    origins '*'
    resource '/public/*', :headers => :any, :methods => :get
  end
end
```

Puis dans *config/application.rb* configurer le middleware.

```ruby
module YourApp
  class Application < Rails::Application
    config.middleware.use Rack::Cors do
      allow do
        origins '*'
        resource '*',
          :headers => :any,
          :expose  => ['access-token', 'expiry', 'token-type', 'uid', 'client'],
          :methods => [:get, :post, :options, :delete, :put]
      end
    end
  end
end
```
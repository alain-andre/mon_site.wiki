
```
rails new test_app --skip-bundle --quiet --database=sqlite3
```

Ajouter dans le Gemfile

```ruby
gem 'bower-rails'

group :production do
  gem 'pg'
  # Use Uglifier as compressoAuthorizationr for JavaScript assets
  gem 'uglifier', '>= 1.3.0'
  # heroku
  gem 'rails_12factor'
end

group :development, :test do
  gem 'rspec-rails', '~> 3.0.0'
  gem 'factory_girl_rails' 
  # Use sqlite3 as the database for Active Record
  gem 'sqlite3'
  # Spring speeds up development by keeping your application running in the background. Read more: https://github.com/rails/spring
  gem 'spring'
  # Simple, Heroku-friendly Rails app configuration using ENV and a single YAML file
  gem 'figaro'
   # Call 'byebug' anywhere in the code to stop execution and get a debugger console
  gem 'byebug'
  # Access an IRB console on exception pages or by using <%= console %> in views
  gem 'web-console', '~> 2.0'
  gem 'pry-remote'
end
```

Exécuter la commande `bundle`.

Créer le fichier *Bowerfile* à la racine du projet.

```javascript
asset 'angular'
asset 'bootstrap-sass-official'
```

Exécuter la commande `rake bower:install`.

Ajouter dans *config/application.rb*

```ruby
    config.assets.paths << Rails.root.join("vendor","assets","bower_components")
    config.assets.paths << Rails.root.join("vendor","assets","bower_components","bootstrap-sass-official","assets","fonts")
    config.assets.precompile << %r(.*.(?:eot|svg|ttf|woff|woff2)$)
  end
end
```

Dans *application.js*, retirer la ligne `//= require turbolinks` et y mettre  `//= require angular/angular`.

Dans *application.css.scss*

```ruby
  *= require_tree .
  */

@import "bootstrap-sass-official/assets/stylesheets/bootstrap-sprockets";
@import "bootstrap-sass-official/assets/stylesheets/bootstrap";
```

Dans *config/routes.rb*, ajouter `root 'home#index'`, créer *app/controlers/home_controller.rb* et y ajouter 

```ruby
class HomeController < ApplicationController
  def index
  end
end
```

Dans *app/assets/javascripts/application.js*

```
test_app = angular.module('test_app',[]);
``` 

Dans *app/views/home/index.html.erb*

```html
<div class="container-fluid" ng-app="test_app">
  <div class="panel panel-success">
    <div class="panel-heading">
      <h1 ng-if="name">Hello, {{name}}</h1>
    </div>
    <div class="panel-body">
      <form class="form-inline">
        <div class="form-group">
          <input class="form-control" type="text" placeholder="Enter your name" autofocus ng-model="name">
        </div>
      </form>
    </div>
  </div>
</div>
```
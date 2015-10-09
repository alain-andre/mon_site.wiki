
```
rails new test_app --skip-bundle --skip-javascript --quiet --database=sqlite3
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

Exécuter la commande `bundle` puis `rails g bower_rails:initialize json`.

Dans le fichier *Bowerfile* à la racine du projet ajouter : 

```javascript
asset 'ionic', 'driftyco/ionic-bower#1.0.0'
asset 'angular-cookie'
asset 'ng-token-auth', '~0.0.28'
```

Exécuter la commande `rake bower:install`.

Ajouter dans *config/application.rb*

```ruby
    config.assets.paths << Rails.root.join("vendor","assets","bower_components","fonts")
    config.assets.precompile << %r(.*.(?:eot|svg|ttf|woff|woff2)$)
  end
end
```

Renommer *application.css* en *application.css.scss* et y ajouter l'appel au css ionic.

```ruby
  *= require_tree .
  */

@import "ionic/css/ionic.css";
```

Dans *config/routes.rb*, ajouter `root 'home#index'`, créer *app/controlers/home_controller.rb* et y ajouter 

```ruby
class HomeController < ApplicationController
  def index
  end
end
```

Dans *app/assets/javascripts/application.js*, retirer la ligne `//= require turbolinks` et y mettre.
  
```javascript
//= require ionic/js/ionic.bundle.js
//= require angular-cookie/angular-cookie.js
//= require ng-token-auth/dist/ng-token-auth.js

test_app = angular.module('test_app', ['ionic', 'test_app.controllers', 'ng-token-auth'])
.run(function($ionicPlatform) {
  $ionicPlatform.ready(function() {
    // Hide the accessory bar by default (remove this to show the accessory bar above the keyboard
    // for form inputs)
    if (window.cordova && window.cordova.plugins.Keyboard) {
      cordova.plugins.Keyboard.hideKeyboardAccessoryBar(true);
      cordova.plugins.Keyboard.disableScroll(true);
    }
    if (window.StatusBar) {
      // org.apache.cordova.statusbar required
      StatusBar.styleDefault();
    }
  });
})
``` 

Dans *app/assets/javascripts/controllers.js*

```javascript
angular.module('test_app.controllers', [])
.controller('AppCtrl', function($scope, $ionicModal, $timeout, $rootScope) {
  // With the new view caching in Ionic, Controllers are only called
  // when they are recreated or on app start, instead of every page change.
  // To listen for when this page is active (for example, to refresh data),
  // listen for the $ionicView.enter event:
  //$scope.$on('$ionicView.enter', function(e) {
  //});

  $rootScope.$on('auth:validation-success', function(ev, user) {
    alert('validation-success');
    console.log(user);
  });

.controller('LoginCtrl', function($scope, $auth) {
  $scope.authenticate = function(oauth) {
    $auth.authenticate(oauth)
      .then(function(resp) {
        // handle success
        console.log(resp);
      })
      .catch(function(resp) {
        // handle errors
      });
  };
});
```

Dans *app/views/home/index.html.erb*

```html
<body ng-app="test_app">
  <ion-nav-view></ion-nav-view> 
</body>
```

Dans *app/views/home/index.html.erb*
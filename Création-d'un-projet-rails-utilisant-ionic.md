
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
  gem "capybara"
  gem "database_cleaner"
  gem "selenium-webdriver"
  gem 'teaspoon-jasmine'
  gem 'phantomjs'
  gem 'sqlite3'
  gem 'figaro'
  gem 'byebug'
  gem 'web-console', '~> 2.0'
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

Dans *app/assets/javascripts/application.js*, retirer la ligne `//= require turbolinks` et y mettre le code suivant.
  
```javascript
//= require ionic/js/ionic.bundle.js
//= require angular-cookie/angular-cookie.js
//= require ng-token-auth/dist/ng-token-auth.js

test_app = angular.module('test_app', ['ionic', 'test_app.controllers'])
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
```

Dans *app/views/home/index.html*

```html
<div ng-app="test_app">
  <ion-nav-view></ion-nav-view> 
</div>
```

Configurer *app/views/layouts/application.html* de façon à prendre en compte les bons javascripts et css.

Ajouter dans *config/application.rb* la prise en compte des fichiers se trouvant dans *assets* qui ne font pas partie des conventions Rails.

```ruby
    config.assets.paths << Rails.root.join("vendor", "assets", "bower_components", "fonts")
    config.assets.precompile << %r(.*.(?:eot|svg|ttf|woff|woff2)$)
  end
end
```

Maintenant il faut ajouter dans le *Gemfile* `gem 'angular-rails-templates'` puis exécuter la commande `bundle install`. 

Ceci permet de prendre en compte tous les templates HTML dans le *$templateCache* en utilisant le pipeline assets. De cette façon, le *$routeProvider* pourra appeler le template qu'il lui faut pour l'URL demandée.

Il ne reste plus qu'à positionner son code *www* de Ionic dans le répertoire *app/assets/javascripts* et voilà l'application tourne sur rails, il est possible de développer le front et le back dans un même projet en écrivant le code une seule fois.

# Tests

Pour utiliser [Capybara](https://github.com/jnicklas/capybara) et [Selenium webdriver](https://github.com/vertis/selenium-webdriver), il faut exécuter la commande `rails generate rspec:install` puis éditer le fichier *spec/spec_helper.rb* comme suit.

```ruby
ENV["RAILS_ENV"] ||= 'test'
require File.expand_path("../../config/environment", __FILE__)
require 'rspec/rails'
require 'rspec/autorun'
require 'capybara/rails'

Dir[Rails.root.join("spec/support/**/*.rb")].each { |f| require f }

ActiveRecord::Migration.check_pending! if defined?(ActiveRecord::Migration)

RSpec.configure do |config|
  config.use_transactional_fixtures = true
  config.infer_spec_type_from_file_location!
  
  config.expect_with :rspec do |c|
    c.syntax = :expect
  end

  config.before(:suite) do
    DatabaseCleaner.clean_with :truncation
    DatabaseCleaner.clean_with :transaction
  end

  config.after(:each) do
    ActionMailer::Base.deliveries.clear
  end

  config.around(:each, type: :feature, js: true) do |ex|
    DatabaseCleaner.strategy = :truncation
    DatabaseCleaner.start
    self.use_transactional_fixtures = false
    ex.run
    self.use_transactional_fixtures = true
    DatabaseCleaner.clean
  end

  config.treat_symbols_as_metadata_keys_with_true_values = true
  config.infer_base_class_for_anonymous_controllers = false
  config.order = "random"
end
```

Il est possible alors de simuler des actions utilisateur côté client. Par exemple, admettons que nous ayons une page avec un champ et un bouton de recherche, la **feature** ressemblerait à ceci dans le fichier *spec/features/search_spec.rb*.

```ruby
require 'spec_helper.rb'

feature "Looking up recipes", js: true do
  scenario "finding recipes" do
    visit '/'
    fill_in "keywords", with: "baked"
    click_on "Search"

    expect(page).to have_content("Baked Potato")
    expect(page).to have_content("Baked Brussel Sprouts")
  end
end
```

Pour le tester, exécuter la commande `rake spec`.

Il est aussi possible de tester les contrôleurs JavaScripts d'AngularJS grâce à **teaspoon**. Il faut commencer par la commande `rails generate teaspoon:install --coffee`. Si des fichiers ne sont pas trouvés lors des tests (dû au fait que PhantomJS agit comme un navigateur et qu'il peut ne pas trouver les fichiers composés de hash fournit par assets), il faut les ajouter dans le fichier *config/initializers/assets.rb* comme ci-dessous.

```ruby
Rails.application.config.assets.precompile += %w( 
  teaspoon.css
  teaspoon-teaspoon.js
  teaspoon-jasmine.js
)
```

Rails est configuré, il faut maintenant ajouter au Bowerfile les paquets suivants : 

```ruby
asset 'angular-resource'
asset 'angular-mocks'
```

Exécuter la commande `rake bower:install` puis appeler les scripts dans *app/assets/javascripts/application.js*.

```javascript
//= require angular-resource/angular-resource
//= require angular-rails-templates
```

Puis pour finir, il reste à ajouter le module dans l'application Angular *app/assets/javascripts/application.js*.

```javascript
test_app = angular.module('test_app', ['ionic', 'test_app.controllers', 'ngResource']){
```

# Sources
* http://angular-rails.com
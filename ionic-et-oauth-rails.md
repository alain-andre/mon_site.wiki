Cet article décrit comment faire une application web en utilisant Angularjs pour le frontend et rails pour la backend. Tout au long de l'article, changez **starter** par le nom de votre application.

# Back end
Pour le back-end, nous utilisons [devise_token_auth](https://github.com/lynndylanhurley/devise_token_auth). Pour les détails de l'installation et de la configuration, lisez cet [article]().

# Front end
Cette partie doit nous permettre de nous **identifier** avec un compte twitter, nous donner **accès** à une partie spécifique et nous afficher une page d'**identification** si nous ne sommes pas encore identifiés. Ce code est fait pour une application indépendante d'un projet rails. Pour une imbrication de ces actions dans un projet rails, il faut consulter l'article [suivant]().

# Préparation
Tout d'abord, nous allons ajouter [ng-token-auth](https://github.com/lynndylanhurley/ng-token-auth) au projet.

```
bower install ng-token-auth --save
```

On doit ensuite ajouter les appels aux scripts. Assurez vous d'avoir *ionic*, *angular-cookie* et *ng-token-auth*.

```javascript
<script src="/js/'ionic/ionic.js"></script>
<script src="/js/angular-cookie/angular-cookie.js"></script>
<script src="/js/ng-token-auth/dist/ng-token-auth.js"></script>
```

Il reste à modifier le fichier *www/js/app.js* et à s'assurer qu'il ajoute la dépendance **ng-token-auth**. Ajoutez la configuration suivante pour le *$authProvider*. L'adressage */auth/twitter* vient du fait que le back-end a créé cette route à l'aide de la commande `rails g devise_token_auth:install User auth`. Si vous avez utilisé autre chose que **auth**, modifiez les adressages.

```javascript
angular.module('starter', ['ng-token-auth'])
  .config(function($authProvider) {
    $authProvider.configure({
      apiUrl: 'http://api.example.com',
      storage:          'localStorage',
      authProviderPaths: {
        twitter:  '/auth/twitter',
        facebook: '/auth/facebook',
        google:   '/auth/google'
      }
    });
});
```
# Création des vues
Maintenant nous allons créer les fichiers suivants dans *www/templates/*: *login.html* et *dashboard.html*. Nous allons nous attaquer aux vues et donc aux contrôleurs.

Ouvrez le fichier *www/index.html* et ajoutez *ng-controller="AppCtrl"*.
 
```html
<body ng-app="starter" ng-controller="AppCtrl">
```

Ouvrez ensuite le fichier *www/js/controller.js* et ajoutez-y les lignes suivantes.

```javascript
angular.module('starter')
 
.controller('AppCtrl', function() {})
.controller('DashCtrl', function() {})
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

Ouvrez le fichier *www/templates/login.html* et ajoutez-y les lignes suivantes

```javascript
<button ng-click="authenticate('twitter')">
  Sign in with Twitter
</button>
```

Ouvrez le fichier *www/js/app.js* et définissons les routes possibles.

```javascript
angular.module('starter')
  .config(function ($stateProvider, $urlRouterProvider, USER_ROLES) {
    $stateProvider
      .state('login', {
        url: '/',
        templateUrl: 'login.html',
        controller: 'LoginCtrl'
      })
      .state('dashboard', {
        url: '/dashboard',
        templateUrl: 'dashboard.html',
        resolve: {
          auth: function($auth) {
            return $auth.validateUser();
          }
        }
      });
      
    $urlRouterProvider.otherwise(function ($injector, $location) {
      var $state = $injector.get("$state");
      $state.go("login");
    });
  });
```

# Sources
* http://devdactic.com/user-auth-angularjs-ionic/
* https://github.com/lynndylanhurley/ng-token-auth
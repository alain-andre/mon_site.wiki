Cet article décrit comment faire une application web en utilisant Angularjs pour le frontend et rails pour la backend. 

# frontend
Tout d'abord nous allons commencer par le frontend. Cette partie doit nous permettre de nous **identifier** avec un compte twitter, nous donner **accès** à une partie spécifique et nous afficher une page d'**identification** si nous ne sommes pas encore identifiés.

# Préparation
Tout d'abord, nous allons ajouter [ng-token-auth](https://github.com/lynndylanhurley/ng-token-auth) au projet.

```
bower install ng-token-auth --save
```

On doit ensuite ajouter les appels aux scripts. Assurez vous d'avoir *angular*, *angular-cookie* et *ng-token-auth*.

```javascript
<script src="/js/angular/angular.js"></script>
<script src="/js/angular-cookie/angular-cookie.js"></script>
<script src="/js/ng-token-auth/dist/ng-token-auth.js"></script>
```

Il reste à modifier le fichier *www/js/app.js* et à s'assurer qu'il ajoute la dépendance **ng-token-auth** et ajoutez la configuration suivante pour le *$authProvider*.

```javascript
angular.module('myApp', ['ng-token-auth'])
    .config(function($authProvider) {
        $authProvider.configure({
            apiUrl: 'http://api.example.com',
            authProviderPaths: {
                twitter:  '/auth/twitter',
                facebook: '/auth/facebook',
                google:   '/auth/google'
            }
        });
    });
```

Ensuite, nous allons créer 3 fichiers dans *www/js*: *controllers.js*, *services.js*, *constants.js* et les ajouter dans le *header* du fichier *index.html*.

```javascript
<script src="js/controllers.js"></script>
<script src="js/services.js"></script>
<script src="js/constants.js"></script>
```
Maintenant nous allons créer les fichiers suivants dans *www/templates/*: *login.html* et *dashboard.html*.

# Création des constantes
Ouvrez le fichier *www/js/constants.js* et ajoutez-y les lignes suivantes (changez **starter** par le nom de votre app). Ceci va nous permettre d'accéder à ces informations de partout dans notre application comme un service; Angularjs les appelle d'ailleurs des **constant service**.

```javascript
angular.module('starter')
 
.constant('AUTH_EVENTS', {
  notAuthenticated: 'auth-not-authenticated',
  notAuthorized: 'auth-not-authorized'
})
 
.constant('USER_ROLES', {
  logged: 'logged_role',
  public: 'public_role'
});
```

# Création des vues
Nous allons maintenant nous attaquer aux vues et donc aux contrôleurs. 

Ouvrez le fichier *www/index.html* et ajoutez *ng-controller="AppCtrl"*.
 
```html
<body ng-app="starter" ng-controller="AppCtrl">
```

Ouvrez ensuite le fichier *www/js/controller.js* et ajoutez-y les lignes suivantes (remplacez toujours **starter** par le nom de votre app).

```javascript
angular.module('starter')
 
.controller('AppCtrl', function() {})
.controller('DashCtrl', function() {})
.controller('LoginCtrl', function($scope, $auth) {
    $scope.authenticate = function(oauth) {
      $auth.authenticate(oauth)
        .then(function(resp) {
          // handle success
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
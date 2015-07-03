# Extending the app

There are several possibilities to enlarge the number of features of the app or to customize the some features. Below are some examples.

* [Multi language](https://github.com/rhansma/uva-goalsetting/wiki/Customization#multi-language)
* [Add statistics](https://github.com/rhansma/uva-goalsetting/wiki/Customization#add-statistics-to-the-dashboard)

## Multi language
The app is now fully in English, but is rather straightforward to translate the app in to Dutch for example. Doing this requires two steps, one is translating the front-end elements, and second is translating the back-end messages. Fortunately most of the messages are produced by the front-end so most of the work will be done there.

**Front-end**
For Angular to be able to translated a plugin must be installed, namely [angular-translate](https://angular-translate.github.io/), this plugin is really easy to use and therefore ideal for a small app like this. When using this plugin on bigger apps one must organize the translations really well, else it can become somewhat messy.

[The guide provided by the creators of the plugin](https://angular-translate.github.io/docs/#/guide) is in my opinion clear enough to get started, but I will give a short explanation below how it must be implemented in this specific app. 

First the module must be injected as dependency in the core module of the app, so in the file _core.client.module.js_ in the folder _public/modules/core_. Afterwards it can be configured in the file _core.client.config.js_ in the folder _public/modules/core/config_. Translations can be added in that exact file, but they can also be extracted to external json-files using the [Static-files-loader](https://angular-translate.github.io/docs/#/guide/12_asynchronous-loading).

After successful configuration of the translate-service, it can be used in the app. There are several ways to translate text:

**Using the filter:**
    
    <p>{{'SOME_TEXT' | translate }}</p>

**Using the directive:**

    <p translate>SOME_TEXT</p>
    <p translate="SOME_TEXT"></p>

**Or by using the service (in a controller):**

    $scope.translatedText = $translate('SOME_TEXT');

**Back-end**
https://github.com/jeresig/i18n-node-2

## Add statistics to the Dashboard

The dashboard is prepared for adding more statistics. A tab structure is created so statistics can easily be added to an other tab. 

    <ul class="tabs">
        <li class="tab-title" ng-class="{active: activeTab === 'statistics'}">
            <a ng-click="openTab('statistics');">Statistics</a>
        </li>
        <!-- Add new tabs here -->
    </ul>

The code snippet above shows a simple structure to add a new tab. Keep in mind to change the _statistics_ keyword with the desired name of the tab.

After adding a tab the code below must be added to create a body for the tab.

    <div class="row" ng-if="activeTab === 'statistics'" data-ng-init="getStatistics()">
        <-- Tab content here -->
    </div>

Again keep in mind to replace the _statistics_ keyword and also replace the initialization function _getStatistics()_. Now it is possible to create more charts, the library used for creation of the charts is [Angular Chart](http://jtblin.github.io/angular-chart.js/). Below is a simple example from the docs of Angular Chart.

    angular.module("app", ["chart.js"]).controller("LineCtrl", function ($scope) {

      $scope.labels = ["January", "February", "March", "April", "May", "June", "July"];
      $scope.series = ['Series A', 'Series B'];
      $scope.data = [
        [65, 59, 80, 81, 56, 55, 40],
        [28, 48, 40, 19, 86, 27, 90]
      ];
      $scope.onClick = function (points, evt) {
        console.log(points, evt);
      };
    });
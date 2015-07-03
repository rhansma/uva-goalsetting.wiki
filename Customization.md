# Customize the app

There are several possibilities to enlarge the number of features of the app or to customize the some features. Below are some examples.

* [Multi language](https://github.com/rhansma/uva-goalsetting/wiki/Customization#multi-language)
* [Add statistics](https://github.com/rhansma/uva-goalsetting/wiki/Customization#add-statistics)

## Multi language
The app is now fully in English, but is rather straightforward to translate the app in to Dutch for example. Doing this requires two steps, one is translating the front-end elements, and second is translating the back-end messages. Fortunately most of the messages are produced by the front-end so most of the work will be done there.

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


## Add statistics


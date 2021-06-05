
* [Dev translations](#dev-translations)
* [Release translations](#release-translations)
	* [How to update English translations](#how-to-update-english-translations)
		* [v3.4 and newer](#v34-and-newer)
		* [v3.x and older](#v3x-and-older)
	* [How to update non-English translations](#how-to-update-non-english-translations)

# Dev translations

Every once in a while we pull translations from Transifex for languages that are 75% complete to include them into the current development stream.

# Release translations

## How to update English translations

### .NET 5.0 (v3.6+)


   ```powershell
   PS> dotnet build /p:RunTranslationApp=true
   ```
          

### v3.4 and v3.5


* Open you favourite command line and run the following command:

   ```powershell
   PS> .\build.cmd -loc
   ```

* As a result you should see two changed files: `English.xlf` and `English.Plugins.xlf` (optional)

  ⚠️ If you have the Plugin Manager installed, do not commit the following addition to `English.Plugins.xlf` because the AppVeyor build would fail:
  ```xml
  <file datatype="plaintext" original="Plugin" source-language="en">
    <body>
      <trans-unit id="Description.Text">
        <source>Plugin Manager</source>
        <target />
      </trans-unit>
    </body>
  </file>
  ```
  (On AppVeyor, we run the translations before we import the Plugin Manager, thus no entry for it would be added.)


### v3.3.x and older

Historically we uploaded English strings to translate roughly two weeks before a release, and translators were notified about it.
We have a policy of including languages that are at least 95% complete, anything less than that will not be included in a release.

💭  Going forward we may choose to upload updated English string more often to give translators more time to get ready. However this may mean some strings may change before a release is cut, and thus may generate more work for translators.


* Open a PowerShell prompts and run the following commands:
    ```powershell
    PS> pushd .\Build\transifex
    PS> .\UpdateLocalEnglishTranslations.ps1 -Configuration Debug
    ```
    NB: if you build in a `Release` mode, make sure to change the configuration argument.
* As a result you should see two changed files: `English.xlf` and `English.Plugins.xlf` (optional)

  ⚠️ If you have the Plugin Manager installed, do not commit the following addition to `English.Plugins.xlf` because the AppVeyor build would fail:

   ```xml
   <file datatype="plaintext" original="Plugin" source-language="en">
     <body>
       <trans-unit id="Description.Text">
         <source>Plugin Manager</source>
         <target />
       </trans-unit>
     </body>
   </file>
   ```
  (On AppVeyor, we run the translations before we import the Plugin Manager, thus no entry for it would be added.)

* Create a PR


## How to update non-English translations

Git Extensions translations are done via Transifex service <a target="_blank" style="text-decoration:none; color:black; font-size:66%" href="https://www.transifex.com/git-extensions/git-extensions/"
title="See more information on Transifex.com"><img src="https://ds0k0en9abmn1.cloudfront.net/static/charts/images/tx-logo-micro.646b0065fce6.png" ></a>.

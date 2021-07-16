
* [Dev translations](#dev-translations)
* [Release translations](#release-translations)
	* [How to update English translations](#how-to-update-english-translations)
		* [.NET 5.0 (v3.6) and newer](#net-50-v36)
		* [v3.4 and v3.5](#v34-and-v35)
	* [How to update non-English translations](#how-to-update-non-english-translations)

# Dev translations

Every once in a while we pull translations from Transifex for languages that are 75% complete to include them into the current development stream.

# Release translations

## How to update English translations

### .NET 5.0 (v3.6+)

* Open you favourite command line and run the following command:

   ```powershell
   PS> dotnet build /p:RunTranslationApp=true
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

* Create a PR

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


* Create a PR


## How to update non-English translations

Git Extensions translations are done via Transifex service <a target="_blank" style="text-decoration:none; color:black; font-size:66%" href="https://www.transifex.com/git-extensions/git-extensions/"
title="See more information on Transifex.com"><img src="https://ds0k0en9abmn1.cloudfront.net/static/charts/images/tx-logo-micro.646b0065fce6.png" ></a>.

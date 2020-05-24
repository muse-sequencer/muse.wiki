The UI can be customized in two different ways: 

1. By means of the internal colour dialog. This is a very simple and user-friendly way, the changes are immediately visible. Many of the colours of the MusE-speficic UI elements can be customized that way.
2. By means of external style sheets. This is generic Qt framework functionality, based on the CSS standard. It's suitable for generic customizing of Qt widgets. See [Qt style sheets](https://doc.qt.io/qt-5/stylesheet-reference.html) for more information.

## Internal colours

The colours can be changed in _Settings->Appearance...->Colours_. The colours are saved in the user-specific MusE-seq.cfg file in the home folder.

Additionally, there is a colour definition file for each theme delivered by MusE (e.g. .../themes/Ardour.cfg). Starting with MusE 3.1, a user-specific file (e.g. ~/.../themes/Ardour.cfc) is saved in the home folder when the theme ("MusE colour scheme") is switched (so the current theme-specific colours are not lost any more), and reloaded when switching back to this theme.

There are also functions to save (.cfc) and load (.cfg/.cfc) the colour definition files manually.

## Style sheets

Similarly, there is a style sheet for each theme (except for the default Light theme) delivered with MusE, that is loaded when a theme is switched (e.g. .../themes/Ardour.qss). It can be overridden by a file of the same name in the home folder (e.g. ~/.../themes/Ardour.qss). There is also an option (in _Settings->Appearance...->Styles_) to "cascade" both these files (if both exist), i.e. the files are merged and if identical rules are detected in both, the user-specific rule overrides the global one. This makes it easy to use the global rules as a basis and selectively change only some of them in the user file.

There is also the possibility to load any other existing style sheet manually instead (provided it's Qt compatible and has the .qss ending).


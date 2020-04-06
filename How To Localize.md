_This guide was created for issue [#40 Separate Localization](https://github.com/slothsoft/mp4-spliterator/issues/40)._

1. In _platform.target_, add Babel feature for the locale, let's say `xx`
1. Create a feature for the locale: you can copy `de.slothsoft.mp4spliterator.nl_de.feature` and replace &lt;nl&lowbar;de&gt; with &lt;nl&lowbar;xx&gt;<br>this step translates the Eclipse platform
1. Create a fragment to translate `de.slothsoft.mp4spliterator`:  you can copy `de.slothsoft.mp4spliterator.nl_de` and rename and translate all _*.properties_ files inside; the files' new name should be  _messages&lowbar;xx.properties_
1. Add the feature with the fragment to the file _Mp4SpliteratorApp.product_ 
1. Start the application with the argument "-nl xx" to see the new locale in action
1. Build everything using Maven Tycho

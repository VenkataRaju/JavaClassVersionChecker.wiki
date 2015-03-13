1. First read [Read Me](https://github.com/VenkataRaju/JavaClassVersionChecker/) file
2. By default scans **.class** files in jar files
3. To scan **.class** files in folders provide extension by using -e flag (please not that, now it won't search in **jar** files, which is default.)<br>
e.g. java -jar java-class-version-checker-&lt;version&gt;.jar -e class FolderPath
4. If you want to search **.class files in both folders and in jar** files provide the jar extension also<br>
e.g. java -jar java-class-version-checker-&lt;version&gt;.jar -e **class,jar** FolderPath
5. For searching .class files in jar files, which are in war file, provide the war and the jar extensions (class is not required as by default it searches for class files in archive (whether extension is provided or not). Please note that this is not the case with .jar. If you provide another extension e.g. war you also need to provide jar).


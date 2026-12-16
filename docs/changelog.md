# Changelog

Alla noterbara ändringar för cooperation dokumenteras här.

Formatet följer [Keep a Changelog](https://keepachangelog.com/) och projektet
använder semantisk versionering.

## Unreleased

### Changed
- NTU-1746: Uppdaterad till Java 25. Querydsl-processorn anges nu explicit som
  annotationsprocessor i `maven-compiler-plugin` (krävs från JDK 23, där
  annotationsprocessorer inte längre körs automatiskt), och `querydsl-apt` har
  flyttats till en isolerad `annotationProcessorPaths` i stället för en vanlig
  `<dependency>`, så dess transitiva beroenden (ecj, classgraph) inte längre
  läcker in på kompileringsklasssökvägen

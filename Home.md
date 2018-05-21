# IntelliJ IDEA Platform Classes

This page contains instructions for the Idea-related part of the course [Programming user interface in Java - NPRG044]
(http://is.cuni.cz/studium/eng/predmety/index.php?do=predmet&kod=NPRG044).

The materials are based on IntelliJ [Platform SDK DevGuide](https://www.jetbrains.org/intellij/sdk/docs/reference_guide/custom_language_support.html)

## Setup

1. Clone git repository with sources (https://github.com/d3slect/nprg044-idea-platform)
1. Download IntelliJ IDEA (Community) from https://www.jetbrains.com/idea/download/
1. Start Idea and install following plugins (via _Configure-Settings_ in welcome dialog or _File - Settings-Plugins_ if you have already created a project):
    * Plugin DevKit
    * Grammar-Kit
    * PsiViewer
1. Select _Import Project_ (in welcome dialog) and select _nprg044-idea-platform_ directory. Choose _Gradle_ from import dialog and wait until import finishes.
1. Open Gradle view (_View - Tool Windows - Gradle_) and run _RunIde_ task (_Tasks - intellij - RunIde_)
1. In new IDEA instance create new project and file with _.srt_ extension
1. To generate parser/lexer code right click on _.bnf/.flex_ file and select _Generate Parser Code/Run JFlex Generator_

## References:
[IntelliJ IDEA](https://www.jetbrains.com/idea/)

[Kotlin programming language](https://kotlinlang.org/)

[IntelliJ Platform SDK DevGuide](https://www.jetbrains.org/intellij/sdk/docs/welcome.html)

[Grammar-Kit github repository](https://github.com/JetBrains/Grammar-Kit) (contains examples of grammars)


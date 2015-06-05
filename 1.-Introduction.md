# Rime Framework v0.1r0
Rime is a lightweight, highly customizable framework utilizing the MVC (Model 2) pattern and HHVM. Though the framework is restricted to this pattern, the packages, **ActionController**, **ActionDispatch**, and **ActionView** are not bound to each other. In fact, the **ActionDispatcher** can be used as a micro-framework by itself. You could incorporate **ActionView** as a template engine. 
## Rime Dependencies
* HHVM 3.8.0 and up (dev is supported)**
* Webserver (All examples are with Apache)
* FastCGI
* RewriteModule
* Most Linux Distributions, some support for MacOSX
* PHPUnit 4.5 ( 4.* may also work )

## Packages
* ActionController v0.1r0
* ActionDispatch v0.1r0
* ActionView v0.1r0
* ActiveSupport ( Under Development )
* ActiveRecord ( Under Development )
* System v0.1r0

## Features
* Template & TwoStep View support with partials
* Web Router capable as operating as a micro-framework
* Custom controller responses (.html, json provided)
* Namespaced
* Fast and efficient (less than 12 objects loaded in some cases)**
* PHPUnit Friendly (TDD is encouraged)

** Subject to change
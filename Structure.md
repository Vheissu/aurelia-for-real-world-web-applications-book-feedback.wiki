## Chapter 01: Introduction
    Book Status
    Who Is This Book For?
    What Is Aurelia?
    Why Aurelia?
        Standards Based
        No Lockin
        Speed & Performance
        Commercial Backing
        Low Learning Curve
        Dependency Free
        Built For Testing
    Code Examples On Github
    What Will I Learn In This Book?

## Chapter 02: Getting Started With Aurelia
    Prepare Your Development Environment
        Working With A Transpiler
        Installing Node.js
        Installing Tooling Dependencies
            Gulp
            Jspm
        The Skeleton Navigation Starter Application
            What Is It?
            Downloading The Starter
            Installing project dependencies
            Running the starter application
                Tests
                    Unit Tests
                    End-to-end Tests
            Cleaning up
            Working With Jspm
                The Jspm Registry
                Npm
                Github
                Without An Alias
                Using An Alias
    Working With Webpack
        Introduction
        Why Webpack?
        Caveats
        Versus Jspm/System.js
        Installing/Managing Dependencies
        Why Is Webpack So Fast?
        Hot Module Replacement
        Working With CSS
    Setting Up Aurelia From Scratch

## Chapter 03: Crash Course In Aurelia
    Conventions
        Binding With @bindable
            With Default Conventions
            Without Default Conventions
        Views and Viewmodels
        Template Binding With .bind
            When The Default twoWay Binding Mode Is Used
    Overriding Default Conventions
        Specifying A Different View Template
        A Viewmodel Without A View Template
        A View Without A Viewmodel (HTML Partials)
        Class Singletons aka Services
    The Basics
        Creating A Viewmodel
        Creating A View
        The Containerless Attribute
        Difference Between Element and DOM.Element
    Booting Up Aurelia
        Browser Support And Polyfills
        Plugins
        Resources
            Global Resources
        Features
            Creating A Feature Module
    Importing & Loading Components

## Chapter 04: Structuring Your Aurelia Applications
    Common Components Of An Aurelia Application
    Strategy #1
    Strategy #2
    Strategy #3
    Strategy #4

## Chapter 05: Templating
    String Interpolation
        Displaying Basic Values
        Conditional String Value
        Conditional Classes
        Dynamic CSS
    Templating Resources
        as-element
        compose
            Examples
        if
        ref
        repeat.for
            Examples
        require
            Requiring Plugin Files
            Requiring CSS Files
            Requiring Scoped CSS
            Requiring HTML Files
        show
        template
        with        
    Value Converters
        Methods
            toView
            fromView
        sanitzeHTML
        Creating A Custom Value Converter
            A Basic Value Converter
            String Parameter
            String Parameter Binding
            Multiple String Parameters
            Object Parameters
            Using fromView

## Chapter 06: Binding
     Introduction
     Binding Syntax
        String Interpolation
        Value Converter Pipe "|"
        Binding Behaviour Ampersand "&"
     Dirty Checking
         Avoid Dirty Checking Using `@computedFrom`
     Observation Strategies
         Observing Arrays
         Observing Objects
             BindingEngine: propertyObserver
     Binding Behaviours
         throttle
         debounce
         updateTrigger
         signal
         oneTime
         Creating A Custom Binding Behaviour
     Binding Modes
         .bind
         .one-way
         .one-time
         .two-way
         Binding Mode Examples
     Binding With Events
         .delegate
         .trigger
         .call
         Event Binding Examples
     Binding With Styles
         Style Binding Using Objects
             Inline Style Object
             Viewmodel Style Object
         Style Binding Using Strings
         Style Binding Using String Interpolation
     Examples
        Binding To innerhtml On An Element
        Binding To textcontent On An Element
        One Way Binding

## Chapter 07: Custom Attributes & Custom Elements
    Introduction
    Custom Attributes
        Convention Based Custom Attribute
        Conventionless Custom Attribute
        Custom Attribute Usage Examples
        Options Attribute
        Dynamic Options Attribute
        Template Controller Attributes
    Custom Elements
        Convention Based Custom Element
        Conventionless Custom Element
        Custom Element With Properties
        Custom Element Usage Examples

## Chapter 08: Events
    User Input Events
        The $event Object
    Using addEventListener/removeEventListener
    The Event Aggregator
        Publishing Events
        Subscribing To Events
    Lifecycle events

## Chapter 09: Forms
    Binding To Form Elements
        Checkboxes
            Binding With Strings
            Binding With Objects
        Radio Elements
            Binding With Strings
            Binding With Objects
        Select Elements
            Single Select Elements
                Binding With Strings
                Binding With Objects
            Multiple Select Elements
        File Input
        Textarea
        Contenteditable
    Form Strategies
        Introduction
        Persisting Form Data
        Multi-step Forms
    Validation
        Roll Your Own Basic Validation
        Working With Validation Libraries
            Validate.js

## Chapter 10: Routing
    Introduction
    Setup and Configuration
        Routing Patterns
            Static Routes
            Parameterised Routes
            Wildcard Routes
        Basic Route Configuration
        Configuring The Router
        Configuring Individual Routes
        Route Custom Data
    Displaying Routes
        ViewPorts
            ViewPort View
            ViewPort ViewModel
    Router Events
        A List of Router Events
        Subscribing To Router Events
    Screen Activation Lifecycle
        configureRouter(config, router)
        canActivate(params, routeConfig, navigationInstruction)
        activate(params, routeConfig, navigationInstruction)
        canDeactivate()
        deactivate()
    Router Pipeline
        Introduction
        Router Pipeline Methods
            addPipelineStep
            addAuthorizeStep
            addPreActivateStep
            addPreRenderStep
            addPostRenderStep
        Creating Pipeline Steps
    Router Recipes
        Using HTML PushState
        Creating Child Routes
        Navigating To Routes From Within Viewmodels
        Navigating To Routes From Within Views
        Working With Query Parameter Values
        Handling Unknown Routes
        Redirecting From Within A Viewmodel
        Getting The Current Route

## Chapter 11: Dependency Injection (DI)
    Introduction
    Injecting Dependencies
        Using The `@inject` Decorator
        Inject Without Using A Decorator
    Resolvers
        Lazy
        All
        Optional
        Creating A Custom Resolver
    Recipes

## Chapter 12: HTTP & Fetch Clients
    Introduction
    HTTP Client
    Fetch Client

## Chapter 13: Integrations & Libraries
    Introduction
    Bootstrap
    jQuery
    jQuery UI
    ReactJS
    KnockoutJS
    Google Polymer

## Chapter 14: Working With Animations
    Introduction
    Animation Interface
    Opt-In Animations
    Animator CSS Plugin

## Chapter 15: Bundling & Exporting
    Introduction
	Bundling
        Jspm/System.js
        Webpack
	Exporting
	Going Into Production
        Jspm/System.js
        Webpack

## Chapter 16: Migrating
    Introduction
        From Angular 1
        From Angular 2
        From Durandal

## Chapter 17: Testing
    Introduction
        What Is Jasmine?
        Test Driven Development (TDD)
        Best Practices
        Mocking/Stubbing
        Testing Viewmodels
        Testing Custom Elements
        Testing Events
        Wallaby.js

## Chapter 18: Example Applications
    Markdown Editor Application
        What you will learn
        Requirements
    Twitter Client Application
        What you will learn
        Requirements
    Chat App Applications
        What you will learn
        Requirements
    Customer Management Application
        What you will learn
        Requirements
    Quiz Application
        What you will learn
        Requirements
    Aurelia Forum
        What you will learn
        Requirements

## Chapter 19: FAQ's & Recipes
    Introduction
    FAQ's
        Setup & Installation
        Dependencies
        Routing
        Templating
        Fetch & HTTP Clients
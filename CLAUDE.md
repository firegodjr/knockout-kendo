# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

knockout-kendo is a library that creates Knockout.js bindings for Kendo UI widgets. It enables two-way data binding between Knockout observables and Kendo UI components.

## Build System

This project uses Grunt for building:

- `npm install` - Install dependencies (required once, or after package.json changes)
- `grunt` - Default task: runs jshint, includes (file concatenation), and uglify (minification)
- `grunt watch` - Watch src/ files and rebuild automatically on changes

Build output:
- `build/knockout-kendo.js` - Concatenated source
- `build/knockout-kendo.min.js` - Minified production build

## Architecture

### Core Binding System

The library uses a factory pattern to generate Knockout binding handlers for each Kendo widget:

- **knockout-kendo-core.js** - Core `BindingFactory` class that creates bindings dynamically
- **knockout-kendo-constants.js** - Shared constants (VALUE, DATA, ENABLE, etc.)
- **knockout-kendo.js** - Main entry file with UMD wrapper that imports all widget bindings

### Widget Binding Files

Each widget has its own file in `src/` (e.g., `knockout-kendoGrid.js`, `knockout-kendoDropDownList.js`) that calls `createBinding()` with a configuration object specifying:

- `name` - The Kendo widget name
- `defaultOption` - Default property for shorthand binding syntax
- `watch` - Observable properties that trigger widget updates
- `events` - Widget events that update observables
- `templates` - Template properties for KO template integration

### Binding Factory Lifecycle

When a binding is initialized:

1. **buildOptions()** - Merges global options with binding-specific options
2. **setupTemplates()** - Configures Knockout templates if `useKOTemplates: true`
3. **getWidget()** - Initializes the Kendo widget on the element
4. **handleEvents()** - Binds widget events to update view model
5. **watchValues()** - Creates computed observables to update widget when view model changes
6. Cleanup via `ko.utils.domNodeDisposal` when element is removed

### Import System

The build process uses grunt-includes with custom `//import` comments. The main file (knockout-kendo.js) imports all widget files, which are concatenated during build.

## Testing

Tests are located in `spec/` directory:
- Test runner: `spec/runner.html`
- Core tests: `knockout-kendo-core.spec.js`
- Widget-specific tests: One `.spec.js` file per widget
- Test factory: `knockout-kendo-bindingSpecFactory.js`

## Development Workflow

When adding a new widget binding:

1. Create `src/knockout-kendoWidgetName.js` with binding configuration
2. Add `//import "knockout-kendoWidgetName.js"` to `src/knockout-kendo.js`
3. Run `grunt` to rebuild
4. Add corresponding test file in `spec/`

When modifying core binding logic:
- Edit `knockout-kendo-core.js`
- Changes affect all widget bindings
- Test thoroughly with multiple widget types

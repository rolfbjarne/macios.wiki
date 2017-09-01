id:
title:Xamarin.Mac
version:3.3.0
releasedate:2017-03-01

<div class="note">
	<b>Master Daily Builds</b>
	This version of Xamarin.Mac will ship as part of Xamarin **dev15.2** releases.
</div>


Requirements
============

- The latest features and API requires Xcode 8.2 and the bundled macOS SDKs;
- Apple Xcode 8.2 requires a Mac running OSX 10.11.5 (El Capitan) or newer;

What's New
==========

This release is built upon our [open sourced SDK](https://github.com/xamarin/xamarin-macios),
using the `master` branch, and include some additional IDE integration tools.

### Assembly Registration Event

During startup the Xamarin.Mac runtime must register all NSObject based classes with the Cocoa runtime. You can read about some detail [here](https://developer.xamarin.com/guides/ios/advanced_topics/registrar/#Registration_of_managed_classes_and_methods).

In a vast majority of cases the default behavior of using the Dynamic Registrar in Debug configuration and Static Registrar in Release is acceptable. However, some very large applications may want to customize this behavior, so a registration event has been added [ObjCRuntime.Runtime.AssemblyRegistration](https://github.com/xamarin/xamarin-macios/pull/1933). 

Applications that register with this event can return false to skip registration of types in a given assemblies (and it's dependencies). Be aware any NSObject derived types declared in any skipped assembly may be subtly broken, so caution is advised with this feature.

### API diff

This is a live document so there's no static list to link to. However our [Jenkins bots](https://jenkins.mono-project.com/job/xamarin-macios-pr-builder/) produce this information for every commit that is being built. Pick on based on `master` and look for the **API diff** link on the left column.
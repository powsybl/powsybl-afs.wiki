## AFS
All AFS modules have been moved to a new [powsybl-afs](https://github.com/powsybl/powsybl-afs) repository. Some modules or packages have been renamed:

### Action DSL
The module's name changed from `powsybl-action-dsl-afs` to `powsybl-afs-action-dsl`.

The package's name changed from `com.powsybl.action.dsl.afs` to `com.powsybl.afs.action.dsl`

### Contingencies
The module's name changed from `powsybl-contingency-afs` to `powsybl-afs-contingency`.

The package's name changed from `com.powsybl.contingency.afs` to `com.powsybl.afs.contingency`

### Security analysis
The module's names changed from `powsybl-security-analysis-afs` to `powsybl-afs-security-analysis` and from `powsybl-security-analysis-afs-local` to `powsybl-security-afs-analysis-local`.

The package's names changed from `com.powsybl.security.afs` to `com.powsybl.afs.security` and from `com.powsybl.security.afs.local` to `com.powsybl.afs.security.local`

## Move AFS-based classes into new modules

Add following module in dependencies if using `ActionScript`.
```xml
<dependency>
  <groupId>com.powsybl</groupId>
  <artifactId>powsybl-action-dsl-afs</artifactId>
  <version>3.1.0</version>
</dependency>
```
Add following module in dependencies if using `ContingencyStore`.
```xml
<dependency>
  <groupId>com.powsybl</groupId>
  <artifactId>powsybl-contingency-afs</artifactId>
  <version>3.1.0</version>
</dependency>
```

## Evolution of AFS nodes storage within MapDB
The way AFS elements are serialized/deserialized within MapDB has evolved in order to anticipate further modifications of the AFS model. This modification does not maintain compatibility with previous versions of **powsybl**. Therefore, AFS data stored within MapDB using a previous version of **powsybl will no longer be readable with V3.1.0**.

## AFS EventBus
Afs `EventBus` is a new notification system that was added to manage Afs Events (Storage Events & Business Events). 
Each `AppStorage` Implementation should have an `EventBus` to which it sends all its events. 

The `EventBus` Interface give us the possibility to add any message broker (kafka, rabbitMQ ...) we want, to be used as an eventBus for our application.

Note: `ListenableAppStorage` and `ForwardingAppStorage` are no longer used, we kept them to maintain a backward compatibility with client applications, use AppStorage instead and use `AppSTorage.getEventBus().addListener(AppStorageListener l)` to add listeners to an `AppStorage` .

## Scripting
`powsybl-scripting` module has been split in two parts. Every AFS relative classes or interfaces have been moved to a new [powsybl-afs-scripting](https://github.com/powsybl/powsybl-afs) module. If you want to use scripting without AFS, you don't have to change anything. If you want to use AFS in your scripts, please add `powsybl-afs-scripting` to your dependencies.

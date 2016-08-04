Perspectives are those icons on the left hand side that group the main features of the CMS into logical blocks. This plugin also supplies the possibility to create your own Angular perspective in Hippo CMS. This page will describe how to do this.

## Prerequisites

This assumes you already have a project up and running and installed the plugin according to the [Installation Instructions](https://github.com/ibronsveld/hippo-ng/wiki/installing-the-plugin)

## Add the perspective logic to the CMS

You can add your own custom perspective panel to the CMS by extending the AngularPanelPlugin class. For example:

```java
public class ConfiguratorPanel extends AngularPanelPlugin {

    public ConfiguratorPanel(IPluginContext context, IPluginConfig config) {
        super(context, config);
    }
}
```

Also, add the javascript and things like that to a subfolder in the webapp directory in the CMS.
The Demo project contains a sample javascript that bootstraps the perspective the right way. This can be used as a reference.

## Configure the CMS through the console

In order to get the perspective to show, you need to configure the CMS through the console. So open the console and navigate to the node '/hippo:configuration/hippo:frontend/cms'

Import the following XML:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sv:node sv:name="angularPerspective" xmlns:sv="http://www.jcp.org/jcr/sv/1.0">
  <sv:property sv:name="jcr:primaryType" sv:type="Name">
    <sv:value>frontend:plugincluster</sv:value>
  </sv:property>
  <sv:node sv:name="angular-perspective">
    <sv:property sv:name="jcr:primaryType" sv:type="Name">
      <sv:value>frontend:plugin</sv:value>
    </sv:property>
    <sv:property sv:name="angular.perspective.icon" sv:type="String">
      <sv:value>ICON_PATH</sv:value>
    </sv:property>
    <sv:property sv:name="angular.perspective.title" sv:type="String">
      <sv:value>NAME_HERE</sv:value>
    </sv:property>
    <sv:property sv:name="extension.panel" sv:type="String">
      <sv:value>service.angular.panel</sv:value>
    </sv:property>
    <sv:property sv:name="plugin.class" sv:type="String">
      <sv:value>org.onehippo.forge.angular.perspective.AngularApplicationPerspective</sv:value>
    </sv:property>
    <sv:property sv:multiple="true" sv:name="wicket.behavior" sv:type="String"/>
    <sv:property sv:multiple="true" sv:name="wicket.extensions" sv:type="String">
      <sv:value>extension.panel</sv:value>
    </sv:property>
    <sv:property sv:name="wicket.id" sv:type="String">
      <sv:value>service.tab</sv:value>
    </sv:property>
  </sv:node>
  <sv:node sv:name="angular-panel">
    <sv:property sv:name="jcr:primaryType" sv:type="Name">
      <sv:value>frontend:plugin</sv:value>
    </sv:property>
    <sv:property sv:name="angular.field.appname" sv:type="String">
      <sv:value>APP_NAME_HERE</sv:value>
    </sv:property>
    <sv:property sv:name="angular.field.config" sv:type="String">
      <sv:value/>
    </sv:property>
    <sv:property sv:name="angular.field.directive" sv:type="String">
      <sv:value>DIRECTIVE_NAME_HERE</sv:value>
    </sv:property>
    <sv:property sv:multiple="true" sv:name="angular.field.javascript.urls" sv:type="String">
      <sv:value>YOUR_SCRIPT_HERE</sv:value>
    </sv:property>
    <sv:property sv:name="plugin.class" sv:type="String">
      <sv:value>CLASS_NAME_HERE</sv:value>
    </sv:property>
    <sv:property sv:name="wicket.id" sv:type="String">
      <sv:value>service.angular.panel</sv:value>
    </sv:property>
  </sv:node>
</sv:node>
```

Open the cms-static node and import this part to ensure the CMS loads it:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sv:node sv:name="angularPerspective" xmlns:sv="http://www.jcp.org/jcr/sv/1.0">
  <sv:property sv:name="jcr:primaryType" sv:type="Name">
    <sv:value>frontend:plugin</sv:value>
  </sv:property>
  <sv:property sv:name="cluster.name" sv:type="String">
    <sv:value>angularPerspective</sv:value>
  </sv:property>
  <sv:property sv:name="plugin.class" sv:type="String">
    <sv:value>org.hippoecm.frontend.plugin.loader.PluginClusterLoader</sv:value>
  </sv:property>
</sv:node>
```

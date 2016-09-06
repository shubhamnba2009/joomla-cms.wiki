# Introduction
In Joomla 1.0 it was possible to create a menu link to an article from the article edit view in the administrator back-end. Joomla is missing this feature since 1.5 and it has a long time since then. Content-Createmenulink plugin recreates the old memories of creating menu item directly from the component view.

This documentation explains how this plugin improves the menu item workflow that differs from old menu item workflow. Separate instruction are also pointed out for admin or developer to enable and make their components compatible with the plugin.

# Old vs New workflow 
Let’s assume that you want to create an article, and a menu item for that article in the front-end of the site. Below are the steps to create menu item via Old workflow and New workflow.
### Old workflow (For com_content component)
1. Navigate to Content > Articles
2. Create a new article.
3. Save the article.
4. Navigate to Menus > Some Menu
5. Create a new menu item
    * Choose a menu item type (Single Article) in the pop-up
    * Choose an article to link to (the article you have just created)
    * Save the menu item.
6. Go to frontend > Navigate to the newly created menu item

### New workflow using Content-Createmenulink plugin(For com_content component)
1. Navigate to Content > Articles > Add new article.
2. Fill all the necessary details in the “Menu Link Options” tab.
3. Save the article
4. Go to frontend > Navigate to the newly created menu item

# Admin Configuration
To enable the new functionality, follow these steps:
1. Navigate to Extension > Plugin.
2. Enable the [Content-Createmenulink] plugin if it is in disabled state.


The plugin comes with a textarea named [Allowed Context]  under its settings. It can be used to enable the plugin for different component views and for other 3rd party components. The text area supports an input in the form [Component.view]. To enable the plugin in more than one component view i.e. both in “Create new article” view and “Create new contact” view, simply add view in the form [Component.view] after the previous component view name in next line . Here is the screenshot for more clarification.

For 3rd party component, admin must check that whether the component is having write event hooks/trigger to trigger the plugin.

The given event hooks explains how the plugin works and which plugin hook works in which way:

1. onContentCreateForm($form,$data) : This function add the additional fields in the component view that are necessary for creation of a menu item. It takes $form and $data as arguments that contains the form to be altered and the associated data with the form respectively. Make sure that this event hook is present in  the component view code.
2. onContentPrepareData($context, $data): This function runs during content preparation and adds the previously saved field data in the fields. It takes $context and $data as its arguments that contains the context for the data and an object containing the data for the form. This event hook must also be present in the component view code.
3. onContentAfterSave($context, $article): This function creates the new menu item by saving the menu data in the menus table. Menu data is passed with the following parameter to the model php file of com_menus component:

      ```$menuData = array(
			'id'                => $data['menuid'],
			'menutype'          => $data['menutype'],
			'title'             => $data['menutitle'],
			'alias'             => $data['menualias'],
			'link'              => 'index.php?option=' . $component . '&view=' . $view . '&id=' . $article->id,
			'type'              => 'component',
			'published'         => 1,
			'parent_id'         => $data['parent_id'],
			'level'             => 1,
			'component_id'      => JComponentHelper::getComponent($component)->id,
			'browserNav'        => 0,
			'access'            => 1,
			'template_style_id' => 0,
			'home'              => 0,
			'language'          => $data['language'],
			'client_id'         => 0,
			'menuordering'      => $data['menuordering'],
		    );```

Therefore this event hook is also necessary for the proper functionality of the plugin.
4. onContentBeforeSave($context, $article): This function is used to pass the form data to the onContentAfterSave() event hook. This is used because form data is erased after clicking the save button. onContentBeforeSave() saves the form data by setting session variable. This session variable is used by the onContentAfterSave() hook. It is also necessary to configure this event hook in 3rd party components.
Separate javascript file is also there inside plg_content_createmenulink folder to provide functionality like copying title to the menu title under [Menu link option] tab. 







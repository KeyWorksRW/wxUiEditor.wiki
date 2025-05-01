Besides creating lambdas that completely handle an event, you can also call event handlers in other classes including your main application class.

As an example, suppose you have a `wxMenu` with a `wxID_ABOUT` menu item. Your main application has implemented an `OnAbout()` handler to process this event. You might then add the following `public:` method to your application's header file:

```C++
public:
    void OnAbout(wxCommandEvent& WXUNUSED(event));
```

To call this method, start by adding the main application's header file to the `local_src_includes` property of the parent window that contains the menu. Now select the wxID_ABOUT menu item and go to the Event tab. Click the three dots to bring up the Event editing dialog, check the `Use lambda` radio button, uncheck the `Capture this` option and check the `Include event parameter`. In the `Lambda Body` edit box, enter:

```C++
wxDynamicCast(wxApp::GetInstance(), MyApp)->OnAbout(event);
```

Now when your user clicks the `wxID_ABOUT` menu item, your main application will process the event instead of the frame window.

To bind to methods in other classes, the process is similar. You need to add the header file for the class to the menu item's parent window. You will need a way to get the instance of the class. You then call:

```C++
wxDynamicCast(class_instance, class_name)->class_method(event);
```
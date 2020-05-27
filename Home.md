# Project GridIron
C++ XHTML "code-beside" Rendering framework with custom control classes similar to ASP.Net. Based on [Oat++](https://github.com/oatpp/oatpp) 

## What Is It?
Oat++ is a C++ webserver/lightweight framework with a great many useful features like routing and authentication. Project GridIron is a dynamic custom UI/tag control system a bit like the ASP.Net codebehind style and with a structure to create custom controls.

## What does the name mean?
Grid(Network/The Internet) Iron("Big Iron"/Server/Mainframe)

## What is "code-beside"?
I made it up. ASP.Net (C#.Net/VB.Net/ASP Classic) is essentially XHTML frontends with functional programming backends. In this sense, Project GridIron is much the same, but based on C++ and the [Oat++ Framework](https://oatpp.io/). Project GridIron does require some minimal boilerplate code, though the pattern will hopefully get "DRY'd up" a little more soon. Interestingly though, Project GridIron brings something I call "autonomous controls" which are <gi:Label auto="true" id="lblTest">Value</gi:Label> instances that automatically create  instances that self-register with the Page and instantly allow another place in the XHTML to reference it by its ID, all without writing any backend code at all. <%=lblTest.Text%> would be automatically replaced with "Value".
In summation, although some minimal boiler code is required to associate a page's C++ and XHTML files, the XHTML and C++ are essentially equal partners, hence "code-beside".

Example endpoint (*the render mechanism is about to change)
```
  ENDPOINT("GET", "/", root) {
    GridIron::Page page("crud-exe/testapp.html");
    GridIron::controls::Label lblTest("lblTest", &page);
    page.RegisterVariable("lblTest_Text", lblTest.GetTextPtr());
    lblTest.SetText("these contents were replaced");
    auto response = createResponse(Status::CODE_200, page.render().c_str());
    response->putHeader(Header::CONTENT_TYPE, "text/html");
    return response;
  }
````
![](https://raw.githubusercontent.com/ProjectGridIron/GridIron/master/github-assets/crud-exe.png)
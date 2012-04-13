EngineFactory is the abstract factory in the Abstract Factory pattern. PythonFactory and FiddleFactory are concrete factories. (_right click and open image to view full size_)
![System](http://dl.dropbox.com/u/15441455/FiddleSalad/System-4-11.png)
The DynamicEditor is the superclass of all FiddleSalad editors. Multiple inheritance is used only for inheriting from Abstract Base Classes and when it simplifies the design. 
![DynamicEditor](http://dl.dropbox.com/u/15441455/FiddleSalad/DynamicEditor-4-11.png)
The ViewModel, part of the [Knockout](http://knockoutjs.com/documentation/introduction.html) Model-View-ViewModel pattern, talks to editors through an instance of the Engine and is created from a SnippetModel instance passed from the server. 
![ViewModel](http://dl.dropbox.com/u/15441455/FiddleSalad/ViewModel-4-11.png)
Here is a minimalistic template, which we'll be using as a starting point for later examples.

``` crystal
require "gobject/gtk/autorun"
require "../src/cairo"

class CairoApp
  @window : Gtk::Window
  

  delegate show_all, to: @window

  def initialize
    @window = Gtk::Window.new
    @window.title = "Simple drawing"
    @window.resize 600,150
    @window.connect "destroy", &->Gtk.main_quit
    darea = Gtk::DrawingArea.new
    darea.connect "draw",&->drawfun 
    @window.add darea
  end

  def drawfun
    context = Gdk.cairo_create(@window.window.not_nil!)
    # ... another code
  end

end

app=CairoApp.new
app.show_all
```

The template creates *Gtk::Window* into which installed *Gtk::DrawingArea* widget.
We will be doing our drawing operations on the *DrawingArea* widget. 
We do all drawing in a *drawfun* method that is a handler for the "*draw*" signal. 
We create the cairo context object from the Gdk::Window of the window.
(Method *Gtk::Window.window* returns the Gdk::Window of the window).
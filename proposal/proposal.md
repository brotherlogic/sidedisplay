# Proposal

Side display is a glancable display that highlights information that I need
to know at any given point in time. The goals of this project are to display
a mix of text an images and arrange it all into a single display that's somewhat
appealing and shows me information that is precient to what I am doing at that
moment. So pulling the task from fokus, cleaning and listening options from
the cluster and so on.

## Design

We break this down into modules and a module produces an output, or nothing. Each
module is responsible for managing it's own state, and handling callbacks. This
might be that the module polls for callbacks but it is the responsibility of the module to trigger an update.

The module can return an image and text. The rendering engine then lays out the
supplied outputs and build the display. The redndering process ensures some
consistency in the layout process - i.e. that the removal of a module display is
not disruptive and that module outputs remain in the same location over the
course.

Modules can also supercede each other - so we might have a 12" cleaning and a 7"
cleaning thing and have one be present if the other is not.

## Proto

The module output is:

```
message SideOutput {
    string module_name = 1;
    string image_url = 2;
    string text = 3;
    float weight = 4;
    repeated string defer_to = 4;
}
```

So a module registers itself (with name) with the server on startup. Each module
runs internally (or can run externally if we wanted in the future).

Each module then updates it's own output periodically:

```
message DisplayRequest{
    SideOuput output = 1;
}
```

A module signals an empty display using a blank image and text proto, but must
send it's module_name in order to support caching. Current output is placed into
a persistent store in order to ensure consistency across restarts.

The server saves this in a display:

```
message Display {
    repeated DisplayModules display_modules = 1;
}

message DisplayModule {
    SideOutput output = 1;
    int32 index = 2;
}

We then use a splitting based approach to laying out modules - new modules cause
a split in an existing window, so we start with a single rectangle, split into 
two squares, then split the right hand square into two rectangles and so on. Modules then stay in their indexed position as new modules come in. The weight determines where new modules are placed in the list. The index is the tree index, modules are placed in the tree according to weight so a module which is rendered in the left stays in the left, unless it's on it's own. A module with a higher weight should get a larger or as large rep than those with lower weights.

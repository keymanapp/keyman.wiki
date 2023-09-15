The following graph shows the general states used in the different implementations of Keyman Engine and the transitions between the states:

```mermaid
graph TD;
    S([start]) -- install --> I(["Installed
    (placed into Keyman file storage)"]);
    I -- uninstall --> S;
    I -- register --> R(["Registered
    (associated with languages)"]);
    R -- unregister --> I;
    R -- disable --> D([Disabled]);
    D -- enable --> R;
    R -- activate --> A([Activated]);
    A -- deactivate --> R;
    A -- disable --> D;
```

(Reference: [Keyman planning conference 2023, session F3](https://docs.google.com/document/d/1Cd6XTvz-VMazdX7z8IY4ClG66aWeoVnhbuqjgBmQmxg/edit?pli=1#bookmark=id.joe7mvxqps4a))
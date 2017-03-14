# Extension
The MegaL visualizer is designed to be extendible and provides several classes and interfaces that are to be used to create custom visualizer adapters. The following part describes the provided classes and additional steps to create custom components.

## General
The project uses a self-made auto-wiring technique. Custom transformer implementations that are registered to the dispatcher are automatically provided to the executable binary interface. Please see as follows.

## org.softlang.megalib.visualizer.transformation.Transformer<R>
This is the main base class to be extended. To create a custom visualizer adapter, hence a transformer, it is obliged to extend this base class and implement all abstract methods. 

Afterwards the new transformer has to be registered to the dispatcher to be provided to the outside. This is achieved using a static class initializer within the concrete implementation (see the example below). It is strictly obliged to extend the Transformer base class, otherwise the dispatcher won't be able to register its factory, because the current implementation uses class loading techniques to scan for subclasses of Transformer.

The following example provides a simple demonstration of the registration:
```Java
package your.package;

import ...

public class CustomTransformer extends Transformer<String> {
    
    static {
        Transformer.registerTransformer("custom", (VisualizerOptions options) -> new CustomTransformer(options));
        FileExtensionFactory.registerFileExtension("graphviz", "dot");
    }

    // properties

    public CustomTransformer(VisualizerOptions options) {
        super(options);
    }

    @Override
    public String transform(Graph g) {
        // transformation of the graph domain model to target class String as defined by the generic type parameter of Transformer
    }

    // custom methods

}

```
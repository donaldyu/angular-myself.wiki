### Executive Summary:

在AngularJS中，一个子scope通常原型继承自父scope。但是在规则之中有一个例外，就是使用了`scope: { ... }`或者使用了`transclusion`的directive -- 这种做法将创造出不会进行原型继承的独立的scope。我们通常在编写可复用的directive组件时会采用这种结构。在directives里，通常默认使用父scope，这意味着无论在directive里面修改任何来自父scope的数据都将会影响到父scope。如果你使用`scope:true`来替换`scope: { ... }`
# Wiki Test Page

## Including Images
[[images/boats.png|width=375px]]

## Highlighting Code

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

```java
ImageProcessor ip = ... // any image
GenericFilter filter = new TschumperleDericheFilter();
try (ProgressMonitor m = new ProgressBarMonitor(filter)) {
    filter.applyTo(ip);
}
```

## Mathematics (see [here](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions))

Inline math: $a+ \frac{b}{4}$

Display math:

$$ f(x) = x^2.$$

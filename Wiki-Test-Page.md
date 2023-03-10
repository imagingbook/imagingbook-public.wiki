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

## Mathematics

Inline math: $a+ \frac{b}{4}$

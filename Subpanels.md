Apart from buttons and simple text entry and static text, one might desire other features from an application. Images may need to be displayed, and there may be a need to extend aplication to more complex graphical interactions.  v0.0.2 intriduced the subpanel and currently only supports image content.  A panel within the main frame of the application winodw may serve this purpose.  Such widgets may expect to be on more than one row of our textual representation of the GUI.  In GUIDeFATE this is represented by a border similar to the window itself. Images are handled through Jouke Visser's [Wx::Perl::Imagick](http://search.cpan.org/dist/Wx-Perl-Imagick/lib/Wx/Perl/Imagick.pm) and appears therefore more powerful than Wx::Image. 

## Subpanel
A panel can be drawn on the main window representation using the "+" character for the corners and "-" and "|" for the horizonal and vertical borders respectively. the first character afer the "+" on the top left corner indicates the type of content, but is optional.  The contents of the drawn frame may indicate the type of content (e.g. Image name).

```
+-------------------------+
| T Subpanel Example      |
+-------------------------+
|                         |
|  +I----------------+    |
|  | image.jpg       |    |
|  |                 |    |
|  |                 |    |
|  |                 |    |
|  +-----------------+    |
|                         |
+-------------------------+
```



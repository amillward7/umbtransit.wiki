# Design
The color blue we are using is (0,90,139) or 0x005A8B.

Text on top of the blue background should be white; i.e., (255, 255, 255) or 0xFFFFFF.

[UMass Boston Brand Manual:](https://www.umb.edu/editor_uploads/images/creative_services/UMassBostonbrandmanual1-10.pdf)

> Primary palette:
> * UMASS BOSTON BLUE:(0,90,139) or 0x005A8B
> * UMASS BOSTON LIGHT BLUE:(160, 207, 235) or 0xA0CFEB
> 
> Secondary Palette:
> * UMASS BOSTON RED:(163, 63, 31) or 0xA33F1F
> * UMASS BOSTON GOLD:(197, 146, 23) or 0xC59217
> * UMASS BOSTON WARM GRAY:(152, 143, 134) or 0x988F86
> * UMASS BOSTON ORANGE:(212, 118, 0) or 0xD47600
> * UMASS BOSTON BEIGE:(167, 158, 112) or 0xA79E70

Java GraphicsEnvironment also provides:Franklin Gothic Book, Franklin Gothic Demi, and Franklin Gothic Heavy, three fonts that are similar to ITC Franklin Gothic STD Book, ITC Franklin Gothic STD Demi, and ITC Franklin Gothic STD Heavy. Those are the fonts that UMass recommends we use for headlines and signatures. For larger amounts of text it recommends we use Kepler STD which the GraphicsEnvironment does not have.

# ResetPassword

In order to use the ResetPassword class as written, the JavaMail library ([download link](https://java.net/projects/javamail/pages/Home#Download_JavaMail_Release)) is required. Look up how to add to the classpath on whatever IDE you use; you will need to add the file `javax.mail.jar`, wherever it is.
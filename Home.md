# Install
>  Private Sub MvcApplication_BeginRequest(sender As Object, e As EventArgs) Handles Me.BeginRequest
>    Response.Filter = New gozeer.translate.TranslateManager(Response.Filter, 'en-us') 
> End Sub 
 
 
# How To Use

### HTML
`
$translate(key:'language.string.key',default:'Default Value');
`

or
`
$translate(key:'language.string.key',default:'Default Value with {0} to {1} parameter',parameters:'source,target');
`

### VB.NET

`
gozeer.translate.CreateKey("language.string.key","Default Value")
`
or
`
gozeer.translate.CreateKey("language.string.key","Default Value with {0} to {1} parameter",new string(){"source","target"})
`

### Entity Framework Model Attribute
`
require(errorMessage:="$translate(key:'language.string.key',default:'Default Value');")
public property PropName as string
`
At this page you can find the features of the Laravel Newsletter Templates.

## Variables
Here you have a list of all available variables:

```````html```````
{{ $subject }}
{{ $recipient->email }}
{{ $recipient->name }} 
{{ $recipient->country }}
``````````````  

## Unsubscribe link
You can add an unsubscribe link to your template. This link will be generated for every subsciber, and it's unique.

#### Usage
```````html```````
{{ $unsubscribe_link }}
``````````````  
**Important!** The unsubscribe link uses the APP_URL from your .env file, make sure this is your application link!
***
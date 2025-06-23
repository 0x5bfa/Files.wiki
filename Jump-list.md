# Jump List

Jump list was introduced in Windows 7 to provide quick access to the frequently accessed, recently accessed files and folders, and user tasks.

There're two kinds of registration systems of destinations, automatic destinations and custom destinations; automatic destinations are controlled by Windows and not customizable on the application side. 

## Physical data store locations

### Automatic destinations

```
%AppData%\Roaming\Microsoft\Windows\Recent\AutomaticDestinations
```

### Custom destinations

```
%AppData%\Roaming\Microsoft\Windows\Recent\CustomDestinations
```

## API surface

### IAutomaticDestinationsList

### IApplicationDestinationsList

### ICustomDestinationsList

## Integration to Windows Shell
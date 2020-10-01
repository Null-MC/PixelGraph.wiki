```
MCPBRP publish -p <pack-file> -d <destination> [-zip]
```

Publishes a resource pack to the defined destination using the rules in the specified profile.

- `-p | --profile`  
The JSON file describing the publishing profile.

- `-d | --destination`  
The target destination for published content; expects a path unless -zip is used.

- `-z | --zip`  
Writes published content to a compressed ZIP archive rather than directory.

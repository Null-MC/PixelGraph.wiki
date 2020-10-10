```
MCPBRP publish -p <pack-file> -d <destination> [-zip]
```

Publishes a resource pack to the defined destination using the rules in the specified profile.

- `-p | --pack`  
The pack properties file describing the pack publishing configuration.

- `-d | --destination`  
The target destination for published content; expects a path unless -zip is used.

- `-z | --zip`  
Writes published content to a compressed ZIP archive rather than directory.

- `-c | --clean`  
Removes all content from the destination directory before publishing.

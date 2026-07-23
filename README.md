## Now apply template to container

```sh
bastille create phpmyadmin 14.1-RELEASE YourIP-Bastille
bastille bootstrap https://github.com/bastille-templates/phpmyadmin
bastille template phpmyadmin bastille-templates/phpmyadmin
```

## License

This project is licensed under the BSD-3-Clause license.

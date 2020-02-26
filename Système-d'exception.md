# Exception personnalisée

Un système d'exception personnalisée a été développé afin de permettre un affichage dynamique et plus "user-friendly" des erreurs pouvant être retourné.

Il existe aujourd'hui 2 types d'exceptions :
- Les exception "**danger**"
- Les exception "**warning**"

Chacune d'entre elles permette de retourner une vue personnalisé ainsi qu'un code http au navigateur.
Les vues des exceptions sont situées dans le dossier ***views/templates/exceptions***

### Classe CustomException

```PHP
/**
 * Class Exception
 */
class CustomException extends Error
{

    const FATAL_ERROR_CODE = 500; // Internal server error
    const WARNING_ERROR_CODE = 303; // See other

    /**
     * @param string $message
     * @param int $code
     */
    public static function fatalError(string $message = "", int $code = self::FATAL_ERROR_CODE)
    {
        if (file_exists("views/templates/exceptions/" . lcfirst(get_called_class()) . ".exc.php")) {

            http_response_code($code);

            // TODO: Maybe extract another value
            extract(["error" => $message]);

            include "views/templates/exceptions/" . lcfirst(get_called_class()) . ".exc.php";
        }
    }

    /**
     * @param string $message
     * @param int $code
     */
    public static function warningError(string $message = "", $code = self::WARNING_ERROR_CODE)
    {
        if (file_exists("views/templates/exceptions/" . lcfirst(get_called_class()) . ".exc.php")) {

            http_response_code($code);

            // TODO: Maybe extract another value
            extract(["error" => $message]);

            include "views/templates/exceptions/" . lcfirst(get_called_class()) . ".exc.php";
        }
    }
}
```

### Classe DangerException

```PHP
class DangerException extends CustomException
{

    public static function unauthorizedException()
    {
        parent::fatalError("Vous n'êtes pas autorisé à consulter cette page");
    }

}
```

### dangerException.exc.php

```PHP
<?php
echo $error;
```

#### Explication

Les classes exceptions seront composées d'une multitude de fonction statique permettant d'être appelé dans un controller.

La méthode statique appelle la méthode parente fatalError afin de retourner le code par défaut (303) avec le message passé en paramètre.

Les méthodes parentes vont retourner un code d'erreur HTTP ainsi qu'appeler la vue _dangerException.exc.php_ correspondante et envoyé le message d'erreur à celle-ci.

## Liens utiles
[Codes HTTP](https://httpstatuses.com/)
[Erreur 500]([https://httpstatuses.com/500](https://httpstatuses.com/500))
[Erreur 303]([https://httpstatuses.com/303](https://httpstatuses.com/303))

1. Download and install [phpStorm](http://www.jetbrains.com/phpstorm/) if you haven't
2. Install the **Remote Call** plugin via the IDE settings->plugins->Browse repositories
3. Once Kint is installed, copy and rename `config.default.php` to `config.php` - leave it in the same directory.
4. Now you can change this line in `config.php`:

        $_kintSettings['pathDisplayCallback'] = "kint::_debugPath";

to (example):

        $_kintSettings['pathDisplayCallback'] = "_kintLine";

and include the following function anywhere, advisably, in the same file

    function _kintLine( $file, $line = NULL )
    {
	// this whole `if()` block is OPTIONAL, delete it if you can't be bothered, or 
	// you can add more directory constants here to shorten your outputted file names.
	// directory constants are usually defined something like this: 
	// define( 'DIR_ROOT', realpath( __DIR__ . '/../../../' ) . '/' );
	if ( strpos( $file, DIR_ROOT ) === 0 ) {
		$shortenedName = 'DIR_ROOT' . DIRECTORY_SEPARATOR . substr( $file, strlen( DIR_ROOT ) );
	} else {
		$shortenedName = $file;
	}

	if ( !$line ) { // means this is called from resource type dump
		return $shortenedName;
	}

	// you can change the href for other editors, however the *class* of the anchor 
	// is used in javascript which stops browser redirection, but still calls the href
	return "<u><a class=\"kint-ide-link\" href=\"http://localhost:8091/?message={$file}:{$line}\">"
			. $shortenedName
			. "</a></u> line <i>{$line}</i>";
    }

Just click on the link under any dump that displays where it was called from and if your editor is open, you will be taken directly to that place in the file.
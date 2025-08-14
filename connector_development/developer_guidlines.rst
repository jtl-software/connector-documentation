Developer Guidlines
====================

Style-Referenz:

Use the PSR12-Code-Standard:
----------------------------
The code should adhere to the PSR-12 coding standard for PHP. This includes rules for coding style, formatting, and naming conventions. Following this standard makes the code more readable and easier to maintain.

In general, the phpcs and phpstan scripts define the rules. Ideally, these should be run locally before pushing changes, in order to correct any potential deviations. If something is overlooked, phpcs and phpstan are also executed on GitLab and will block the merge in a merge request if errors are present.

Alignment of multiple equal signs in consecutive lines:
-------------------------------------------------------
When assigning values to multiple variables, the equal signs in consecutive lines should be aligned. This improves readability and makes the code look cleaner

Example::

    $name    = 'John';
    $age     = 25;
    $country = 'USA';

What not to do::
    $name='John';
    $age=25;
    $country='USA';

Use Fully Qualified Names (FQN) for Global PHP Functions:
---------------------------------------------------------
Always use the Fully Qualified Name (FQN) when referencing global PHP functions such as is_array() or is_null() to avoid naming conflicts and improve code clarity.

Example::

    if (\is_array($var)) {
        // do something
    }

What not to do::

    if (is_array($var)) {
        // do something
    }

Always declare properties:
--------------------------
Declare types for class properties to ensure type safety and help catch errors during development.

Example::

    class Person {
        private string $name;
        private int $age;
    }

What not to do::

    class Person {
        private $name;
        private $age;
    }


Use strict types:
-----------------
Enable strict types to enforce type checks at runtime.
This helps detect errors early and improves code reliability.
Even the return type void must be explicitly declared in the function signature (: void)

Example::

    <?php
    declare(strict_types=1);

    function add(int $a, int $b): int {
        return $a + $b;
    }

What not to do::

    <?php

    function add($a, $b) {
        return $a + $b;
    }

Add PHPDoc with Array Type Declarations for PHPStan:
----------------------------------------------------
Add PHPDoc comments with array type declarations to help static analysis tools like PHPStan understand the expected data types.
Use the format array<int, string> or a comparable format.

Example::

    /**
    * @var array<int, string>
    */
    $names = ['John', 'Jane', 'Jim'];

What not to dot::

    /**
    * @var array[]
    */
    $names = ['John', 'Jane', 'Jim'];

or::

    $names = ['John', 'Jane', 'Jim'];

Write a DocBlock for Every Method::

    /*
    * Include a short description of the method when necessary
    *
    * @param string                $stringVar
    * @param array<string, string> $stringArr
    * @return void
    * @throws \Exception
    */
    public function testString(string $stringVar, array $stringArr): void
    {
        // ...
    }

Do Not Use DocBlocks at the Top of a File (e.g., to specify the author)::

    <?php

    declare(strict_types=1);

    // NO DOCBLOCK HERE

    class Test {
    // ...
    }

Example DocBlock for Return Type $this and new self::

    /*
    * Include a short description of the method when necessary
    *
    * @param string $stringVar
    * @return $this
    * @throws \Exception
    */
    public function testString(string $stringVar): self
    {
        // ...
	    return $this
    }

    /*
    * @param string $stringVar
    * @return self
    */
    public function testString(string $stringVar): self
    {
    // ...
    return self::$instance
    }

Merge Requests (MRs) are automatically blocked if code quality decreases. (via phpstan or phpcs):
-------------------------------------------------------------------------------------------------
This ensures that code quality is maintained and reduces the likelihood of introducing bugs or regressions.


Branch namen:
-------------
Branch names should follow this pattern: feature/ or bugfix/ or refactor/ + ticket number with hyphen + underscore short ticket description (use underscores instead of spaces).
Example: feature/CO-1234_push_price_xy oder bugfix/CO-4321_update_wrong_return_type

Use Imperative Mood in Git Commit Messages:
-------------------------------------------
Write Git commit messages in the imperative mood to make them concise and easier to read.
This helps clearly communicate the intent of the commit.
Do not include Jira ticket numbers in commit messages.

Example::

    Add new feature
    Fix bug in login form
    Update documentation

What not to do::

    Added a new feature
    Bug in login form is fixed
    Documentation is updated
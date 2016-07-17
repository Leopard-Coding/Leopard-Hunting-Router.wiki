You can check the parameters with any regular expression you want just add an array to the startRouting()-method with the pattern:
`$Routing = HuntingRouter::startRouting([
      'page' => [
            'pattern' => '#^(home|news|impressum)$#'
      ]
]);`
If the parameter _page_ is not _home_, _news_ or _impressum_ _$Routing_ will be false, otherwise it will be true.

As well as you can check if a parameter is a specific typeof variable like integer, boolean, alpha or alphanumeric:
`$Routing = HuntingRouter::startRouting([
      'page' => [
            'only' => 'integer'
      ]
]);`
Same as at the top, $Routing contains if routing was successful or not.
# From Version 0 to Version 1
## Backwards incompatible changes
 * Helpers are no longer in the global namespace, have been moved to L5Api\Helpers
 * Two model properties were changed to non-static to better reflect how existing similar Laravel model properties work;
   * The model static property $localWith has been changed to a non-static
   * The model static property $transformer has been changed to non-static 
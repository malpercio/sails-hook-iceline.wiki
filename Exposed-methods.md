As you can imagine, we have some methods to manage the soft delete option.

### Index
1. [softDelete](#softdelete)
1. [findActive](#findactive)
1. [findInactive](#findinactive)
1. [Additional Notes](#additionalnotes)

## softDelete

* **softDelete(query[, cb])**

  Updates the deletedAt attribute (and saves it to the database) to this moment.

  Parameters:
  - fx : elements to be soft deleted
  - cb : callback to be executed

  Returns: An array of elements affected or a Promise (yup, just as a waterline method)

## findActive

* **findActive(query[, cb])**

  Finds the non-deleted elements in our database.

  Parameters:
  - fx : elements to be search for
  - cb : callback to be executed

  Returns: An array of elements found or a Promise (yup, just as a waterline method)

## findInactive

* **findInactive(query[, cb])**

  Finds the soft deleted elements in our database.

  Parameters:
  - fx : elements to be search for
  - cb : callback to be executed

  Returns: An array of elements found or a Promise (yup, just as a waterline method)

## Additional Notes

If you use plain old Model.find from waterline, you will get both the soft deleted and the non-deleted elements. Useful in some situations (if you ask me). You can replicate the above find(Insert adjective) methods by adding to your query `deletedAt: null` or its negation.
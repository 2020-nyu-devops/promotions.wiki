Nellie made a note in [PR #114](https://github.com/2020-nyu-devops/promotions/pull/114):

I have some commented out code in `service.py` which should help the person who picks up the query ticket. Simply uncommenting them does not work (breaks the behave tests despite `nosetests` working).

```
# query string arguments NOTE: Whoever is doing the query ticket should probably uncomment these and
# try to make it work with the list function in the promotion collection
# --------------------------------------------------------------------------------------------------
promotion_args = reqparse.RequestParser()
promotion_args.add_argument('title', type=str, required=False, help='List Promotions by title')
promotion_args.add_argument('promo_code', type=str, required=False, help='List Promotions by promo code')
promotion_args.add_argument('promo_type', type=str, required=False, help='List Promotions by promo type')
promotion_args.add_argument('amount', type=int, required=False, help='List Promotions by the amount discounted')
promotion_args.add_argument('start_date', type=str, required=False, help='List Promotions by start date')
promotion_args.add_argument('end_date', type=str, required=False, help='List Promotions by end date')
promotion_args.add_argument('duration', type=int, required=False, help='List Promotions by duration')
promotion_args.add_argument('active', type=str, required=False, help='List Promotions by active status')
promotion_args.add_argument('is_site_wide', type=str, required=False, help='List Promotions by site wide status')
promotion_args.add_argument('product', type=int, required=False, help='List Promotions by a product') 
```

She also said:

```
    def get(self):
        """ Returns all of the Promotions """
        # This is the way we could implement the function if we were following the professors example
        # whoever is doing the query ticket should probably try to do it this way.
        # ------------------------------------------------------------------------------------------
        # args = promotion_args.parse_args()
        # app.logger.info(args)
        # promotions = Promotion.find_by_query_string(args)
        # results = [promotion.serialize() for promotion in promotions]
        # app.logger.info("Returning %d promotions", len(results))
        # return results, status.HTTP_200_OK
```
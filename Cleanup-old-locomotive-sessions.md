Shopinvader on locomotive accumulates sessions forever.

In monogdb there is a session collection that can grow very large.

You can clean it up with a query like this:

`db.getCollection("sessions").deleteMany({"updated_at": {$lt: ISODate("2023-12-06")}})`
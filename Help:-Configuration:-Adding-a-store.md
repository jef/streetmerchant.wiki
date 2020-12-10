You have to create a new *.ts file for the store e.g. /src/store/model/medimax.ts
Simplest way is to make a copy of an existing store and then adjust all the necessary parameters.

After that, you only have to edit /src/store/model/index.ts and add the new store at two places in the same format like the other stores.

Finally you have to add the store to /.env
That's it.
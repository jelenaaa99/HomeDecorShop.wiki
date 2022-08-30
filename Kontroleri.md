# InitialDataController

Inicijalan unos podataka u bazu.

# UsersController

* GET api/users - dohvatanje svih korisnika
* GET api/users/{id} - dohvatanje pojedinačnog korisnika sa prikazom svih njegovih porudžbina
* POST api/users - registracija (unos novih korisnika)
* DELETE api/users/{id} - brisanje

# TokenController

* POST api/users - kreiranje novog tokena za autorizaciju (swagger specifikacija - primer request-a)

# CategoriesController

* GET api/categories - dohvatanje svih kategorija
* POST api/categories - unos kategorije
* DELETE api/categories/{id} - brisanje kategorije

# ProductsController

* GET api/products - dohvatanje svih proizvoda
* GET api/products/{id} - dohvatanje pojedinačnog proizvoda
* POST api/products - unos proizvoda sa upload-om slike
* DELETE api/products/{id} - brisanje proizvoda (swagger specifikacija)

# OrdersController

* GET api/orders - prikaz svih porudžbina
* POST api/orders - unos porudžbina (swagger specifikacija - primer request-a)

# UserUseCaseController

* PUT api/userusecase - dodela slučaja korišćenja pojedinačnom korisniku

# UseCaseLogsController

* GET api/usecaselogs - pretraga svih slučaja korišćenja po svojstvima UseCaseName i UserEmail
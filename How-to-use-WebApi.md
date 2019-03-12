La réception des données se fait par le contrôleur de la classe (Voir values controller)
Le contrôleur appelle son service qui lui fait les requêtes à la base de données 
var query = (from something in context.Mapping select new Classe() { id = something.Id, name = something.name }).ToList();
return )

Ne pas oublier d'ajouter le DbSet dans le DbContext

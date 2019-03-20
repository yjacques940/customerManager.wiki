La réception des données se fait par le contrôleur de la classe (Voir values controller)
Le contrôleur appelle son service qui lui fait les requêtes à la base de données 
var query = (from something in context.Mapping select new Classe() { id = something.Id, name = something.name }).ToList();
return )

Ne pas oublier d'ajouter le DbSet dans le DbContext


Étapes : 
1- Créer le model de votre base de donnée. Utiliser le BaseModel pour avoir le Id et le IsActive. 
*METTRE TOUS LES CHAMPS DE LA TABLE* . 
*Ne pas oublier le naming, il est important puisque le mapping est fait de facon automatique : BD = name_description, le nom de la propriété va être NameDescription.
2- 
# Tutorial na vytvorenie demo aplikácie "kuchárska kniha"

1. Naklonovať základnú aplikáciu s [GitHub-u](https://github.com/hudikm/CookbookExample.git)
   Zakladný program obsahuje aktivitu `MainActivity` a pomocne triedy:
   - `model->Recipe` ... Predstavuje triedu reprezentujucu datovy typ jedne recept
   - `model->Singleton` ... Trieda jedináčik, ktorá drží inštanciu načítanych dát: Pristup cez: `List<Recipe> getRecipes()` a `setRecipes(List<Recipe> recipes)` 
   - `utilities->LoadData` ... Pomocná trieda na načítanie dát so suboru recepty.json a deserializáciu json retazca do java objektu




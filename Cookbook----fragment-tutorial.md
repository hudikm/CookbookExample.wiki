# Tutorial na vytvorenie demo aplikácie "kuchárska kniha"

1. Naklonovať základnú aplikáciu s [GitHub-u](https://github.com/hudikm/CookbookExample.git)

   Zakladný program obsahuje aktivitu `MainActivity` a pomocne triedy:
   - `model->Recipe` - Predstavuje triedu reprezentujucu datovy typ - jeden recept
   - `model->Singleton` - Trieda jedináčik, ktorá drží inštanciu načítanych dát: Pristup cez: `List<Recipe> getRecipes()` a `setRecipes(List<Recipe> recipes)` 
   - `utilities->LoadData` - Pomocná trieda na načítanie dát so suboru recepty.json (adresar assets) a deserializáciu json retazca do java objektu

2. Doplnte do `activity_main.xml` view kontajner do ktorého sa bude vkladať nový fragment
 ````xml 
    <FrameLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_alignParentEnd="true"
        android:layout_alignParentTop="true"
        android:id="@+id/listFrameLayout">
    </FrameLayout>
 ````
poznámka: uistite sa, ze ste pridali id _listFrameLayout_ danemú kontajneru



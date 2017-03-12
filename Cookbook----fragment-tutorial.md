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

3. Vytvorte novú triedu typu fragment s názvom RecipeFragment (môžete použiť `new -> fragment -> fragment(list)`, pozn. odčiarknite generovanie factory metód, nie je ich treba). Tento fragment bude zobrazovať zoznam receptov: názov + obrázok

    Násladne budú vygenerované tieto súbory:
    - _ RecipeFragment.java _ - fragment trieda
    - _ fragment_item_list.xml _ - layout fragmentu
    - _ fragment_item.xml _ - layout jedného riadku v zozname (RecycleListView)




# Tutorial na vytvorenie demo aplikácie "kuchárska kniha"
### Ukážka finálnej aplikácie: [galéria](../Galeria)

***

1. Naklonovať základnú aplikáciu s [GitHub-u](https://github.com/hudikm/CookbookExample.git)

   Zakladný program obsahuje aktivitu `MainActivity` a pomocné triedy:
   - `model->Recipe` - Predstavuje triedu reprezentujucu datovy typ - jeden recept
   - `model->Singleton` - Trieda jedináčik, ktorá drží inštanciu načítanych dát: Pristup cez: `List<Recipe> getRecipes()` a `setRecipes(List<Recipe> recipes)` 
   - `utilities->LoadData` - Pomocná trieda na načítanie dát zo suboru recepty.json (adresar assets) a deserializáciu json reťazca do java objektu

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

3. Vytvorte novú triedu typu fragment s názvom _RecipeFragment_ (môžete použiť `new -> fragment -> fragment(list)`, pozn. odčiarknite generovanie factory metód, nie je ich treba). Tento fragment bude zobrazovať zoznam receptov: názov + obrázok

    Násladne budú vygenerované tieto súbory:
    - _RecipeFragment.java_ - fragment trieda
    - _fragment_recipe_list.xml_ - layout fragmentu
    - _fragment_recipe.xml_ - layout jedného riadku v zozname (RecycleListView)
    - _MyRecepyRecyclerViewAdapter.java_ - trieda implementujúca recycleView adapter

4. Urobte nasledujúce úpravy v _RecipeFragment_
   - upravte interface `OnListFragmentInteractionListener`, aby mal nasledovnú metódu `void onListFragmentInteraction(Recipe item, int position);`
       - `Recipe item` - objekt typu recept, ktorý bol vybraný zo zoznamu - užívateľ naň klikol
       - `int position` - pozícia (index) objektu v zozname `List<Recipe>`, tento list je uložený v Singleton objekte
   - inicializujte RecycleView dynamický zoznam
   ````java
       RecyclerView recyclerView = (RecyclerView) view;
       recyclerView.setLayoutManager(new LinearLayoutManager(context));  
       recyclerView.setAdapter(new MyRecepyRecyclerViewAdapter(Singleton.getInstance().getRecipes(), mListener));
   ````
5. Upravte _fragment_recipe.xml_, aby obsahoval `ImageView` (malý nahľadový obrázok) s id: _smallImage_ a `TextView` id: _content_ názov receptu

6. Upravte _MyRecepyRecyclerViewAdapter_ 
    - upravte vnorenú triedu Viewholder: v konštruktore najdi inštancie UI prvkov vytvorených v súbore _fragment_recipe.xml_ (_ImageView a TextView_). pozn. `itemView.findviewById(...)`
    - upravte _MyRecepyRecyclerViewAdapter_, aby pracoval s dátami uloženými v liste typu `List<Recipe>`
    - upravte `onBindViewHolder`, aby pracoval s dátami receptov t.j. naplnťe vytvorené UI dátami a zároveň si uložte do viewHoldera referenciu na dáta konkrétneho receptu

      ````java
          holder.recipe = recipes.get(position);
          holder.mImageView.setImageBitmap(recipes.get(position).getBitmapFromAsset(context));
          holder.mContentView.setText(recipes.get(position).title);
      ````
      + každému prvku v zozname pridajte OnClickListener:

 ````java
 holder.mView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (null != mListener) {
                    // Notify the active callbacks interface (the activity, if the
                    // fragment is attached to one) that an item has been selected.
                    mListener.onListFragmentInteraction(holder.mItem,position);
                }
            }
        }); 
 ````

7. Upravte hlavnú triedu `MainActivity`
     - Pomocou supportFragment manažéra pridajte nový RecipeFragment do pripraveného kontajnera

     ````java
        FragmentTransaction fragmentTransaction = getSupportFragmentManager().beginTransaction();
        fragmentTransaction.replace(R.id.listFrameLayout, RecipeFragment.newInstance());
        fragmentTransaction.commit();
     ````
     - implementujte interface `RecipeFragment.OnListFragmentInteractionListener`
8. Otestujte aplikaciu. Použite Toast na vypisanie informácie o recepte na ktorý užívateľ klikol:

   ````java
   //MainActivity.java
   @Override
    public void onListFragmentInteraction(Recipe item, int position) {
        Toast.makeText(this,item.title,Toast.LENGTH_SHORT).show();
      }
   ````

***
## Fragment detail

9. Vytvorte nový prázdny fragment s názvom DetailFragment
   - V triede `DetailFragment` vytvorte factory metódu _newInstance_, ktorá vráti inštanciu novo vytvoreného fragmentu. Factory metóda by mala mať vstupný parameter _position_, ktorý informuje novú aktivitu o tom, ktorý recept má zobraziť.
````java
   public static DetailFragment newInstance(int position) {
        DetailFragment fragment = new DetailFragment();
        //Vytvorenie bundle objektu, za pomoci ktoreho odoslete index(poziciu v liste) receptu
        Bundle args = new Bundle();
        args.putInt(ARG_PARAM1, position);
        fragment.setArguments(args); // Ulozenie bundle objektu vo vytvorenom fragmente
        return fragment;
    } 
```` 
* Uložený `Bundle`objekt získate v novom fragmente pomocou príkazu `getArguments`
10. Upravte layout súbor prisluchajúci k `DetailFragment` aby obsahoval _ImageView, ListView, TextView_
 ````xml
 <?xml version="1.0" encoding="utf-8"?>
<ScrollView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent">
    <LinearLayout
        android:layout_width="fill_parent"
        android:layout_height="fill_parent"
        android:orientation="vertical">

        <ImageView
            android:layout_width="252dp"
            android:layout_height="168dp"
            app:srcCompat="@android:drawable/progress_indeterminate_horizontal"
            android:id="@+id/recipeImage" />

        <ListView
            android:layout_width="wrap_content"
            android:layout_height="250dp"

            android:id="@+id/ingredientsList" />

        <TextView
            android:text="TextView"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:id="@+id/detailRecipe" />
    </LinearLayout>
</ScrollView>
 ````
11. V triede `DetailFragment` naplnte vytvorené UI dátami o danom recepte. Pri _listView _prvku použite ako adaptér _ArrayAdapter_: 

````java
new ArrayAdapter<String>(getContext(), android.R.layout.simple_list_item_1, Singleton.getInstance().getRecipes().get(position).ingredients)
```` 

12. Vytvorte funkcionalitu, aby po kliknutí na recept v zozname receptov sa zobrazil o tomto recepte detail. Inak povedané, treba vytvoriť novú inštanciu DetailFragmentu a zobraziť ju (_FragmentManager_) pri volaní metódy `onListFragmentInteraction` v MainActivity. 


***
## Vytvorte funkcionalitu otáčania

1. V adresári `res` vytvorte nový adresár `layout-land`. V novo vytvorenom adresári vytvorte súbor `activity_main.xml` a následne obsah prepíšte na:
````xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="fri.uniza.sk.cookbookexample.MainActivity"
    android:weightSum="10">

    <FrameLayout
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:layout_weight="3"
        android:layout_alignParentEnd="true"
        android:layout_alignParentTop="true"
        android:id="@+id/listFrameLayout">

    </FrameLayout>

    <FrameLayout
        android:layout_weight="7"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:id="@+id/detailFragment">

    </FrameLayout>
</LinearLayout>
````
      **Tento vytvorený layout sa bude zobrazovať pri rotácii displeja (landscape)** 

2. Implementujte funkcionalitu, že pri _landscape_ zobrazení sa zobrazia dva fragmenty vedľa seba, to znamená, na ľavo sa zobrazí zoznam receptov a na pravo sa zobrazí detail o konkrétnom recepte. Na to aby ste to spravili, využite tú vlastnosť, že sa menia layouty v závislosti na rotácii zariadenia:
  - pri landscape móde cez findViewByID by ste mali nájsť inštanciu _detailFragment_ containera a v prípade portrait zobrazenia inštancia nebude nájdá čiže bude _null_. 

3. Vyskúšajte použiť _addToBackStack()_ metódu na uloženie fragmentu do zásobníka, aby funkcionalita bola nasledovná:
   *  V "Portrait" móde po zobrazení detailu o recepte môže užívateľ kliknúť na spätné tlačítko a aplikácia sa opätovne vráti do zoznamu receptov. V zozname receptov sa pri stlačení spätného tlačidla aplikácia ukončí. 
   *  V "Landscape" móde sa aplikácia pri stlačení spätného tlačidla ihneď ukončí. 

4. Ošetrite prípad _konfiguračnej zmeny_, kedy sa vám reštartuje aplikácia, aby si aplikácia zapamätala posledný zvolený recept a pri rotácii obrazovky ho následne priamo zobrazila. Pre dosiahnutie kontinuálnej funkcionality spätného tlačítka v aplikácii, treba pri zmene orientácie displeja z "portrait" na "landscape", vymazať zásobník uložených fragmentov. `popBackStack()`  




# Contents:
1. [Expected deliverable](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-1#1-expected-deliverable)
  1. [Functional requirements](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-1#1i-functional-requirements)
  2. [Non-Functional requirements](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-1#1ii-non-functional-requirements)
2. [Targeted SDKs](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-1#2-targeted-sdks)
3. [Third-party products and technology](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-1#3-third-party-products-and-technology)
4. [What does it do? (addressing functional requirements)](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-1#4-what-does-it-do-addressing-functional-requirements)
5. [How we accomplished this. (the implementation details, also addressing the non-functional requirements)](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-1#5-how-we-accomplished-this-the-implementation-details-also-addressing-the-non-functional-requirements)
6. [Sanity Tests](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/wiki/Stage-1#6-sanity-tests)

---

## 1. Expected deliverable

### 1.i. Functional Requirements
* **Movie Search** - The ability to query database using a text string matching the name or part of the name of a movie.
* **Movie Lists** - The application must be able to present a list of movies and relevant details according to the following set of criteria:
 * **Now Playing Movies** - Movies currently in theaters.
 * **Upcoming Movies** - Movies soon to premiere on Theaters.
 * **Most Popular** - Movies that have become popular.
* **Movie Details** - When one item of any of the previous lists is selected, the user is presented with a detailed view of the movie (images and data only, no streaming video is required).

### 1.ii. Non-functional Requirements
* **Connectivity** - The presented data is strictly bound to an existing connection to the TMDb API. No functionality is required under no connectivity. User must be informed accordingly.
* **Task execution** - Access to the API must be performed asynchronously, and the result must be presented regardless of the orientation of the device being changed during the asynchronous call.
* **Testing** - Unit testing must cover the previously described functionalities. 

## 2. Targeted SDKs
The application targets SDK 23 (Android "Marshmallow" - v.6.0) and supports SDK 15 (Android "Ice Cream Sandwich" - v.4.0.3 - v.4.0.4) as a minimum, as defined in the the Gradle build configuration (`build.gradle`):

```gradle
android {
    compileSdkVersion 23
    buildToolsVersion "23.0.2"

    defaultConfig {
        applicationId "pt.isel.pdm.li51n.g4.tmdbisel"
        minSdkVersion 15
        targetSdkVersion 23
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}
```

## 3. Third-party products and technology
We developed this application using [Retrofit](http://square.github.io/retrofit), an HTTP Client, and [Picasso](http://square.github.io/picasso/), an image download library, both by [Square](http://square.github.io/). Retrofit wraps the functionality of an HTTP client for sending out requests and handling replies, both synchronously and asynchronously. Also, it has the ability to use a serialization library, such as Google's [GSON](https://github.com/google/gson) to deliver POJOs (Plain old Java Objects) from JSON replies, which is a perfect match for the TMDB API.

## 4. What does it do? (addressing functional requirements):
TMDbISEL_Tag 1.0 is an Android client for the TMDbISEL API. Provided there is a connection to the internet, it will download and display a list of movies downloaded from the TMDB API, allowing the user to **search** a specific movie or select a list type from (Now Playing, Upcoming, Most Popular):

![Navigation Drawer](https://cloud.githubusercontent.com/assets/5563668/12375055/494170da-bca9-11e5-97f5-f38420022167.PNG)
![List](https://cloud.githubusercontent.com/assets/5563668/12375054/491bffee-bca9-11e5-8801-cddb4c98a6de.PNG)
 
It displays the detail of a movie selected from the list:

![Detail](https://cloud.githubusercontent.com/assets/5563668/12375092/7c1d307e-bcaa-11e5-92ba-48b0b32b8858.PNG)

And, as required, it displays information about the users and the API, using the "About" feature under the application menu:

![Menu](https://cloud.githubusercontent.com/assets/5563668/12375057/4942cca0-bca9-11e5-8de6-64ac3a7d724f.PNG)

![About Page](https://cloud.githubusercontent.com/assets/5563668/12375053/48f9a020-bca9-11e5-871c-3da5e232a8f3.PNG)

## 5. How we accomplished this. (the implementation details, also addressing the non-functional requirements):
### Support for reorientation:
We use one single activity ([`MainActivity`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE1/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/MainActivity.java)) and different Fragments: 

* [`MovieListFragment`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE1/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/controller/MovieListFragment.java) (retained) for displaying lists of movies;

* [`MovieFragment`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE1/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/controller/MovieFragment.java) for displaying detail about the selected movie. 

This way we can make sure the user experience remains consistent across activity lifecycle events (destruction / creation) which occur from reorienting the device. 

### Application Start:
`MainActivity` is the main entry point, as declared under the `<application>` tag of the application's [`AndroidManifest.xml`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE1/TMDBISEL/app/src/main/AndroidManifest.xml) file:

```xml
<activity
    android:name=".MainActivity"
    android:label="@string/app_name"
    android:theme="@style/AppTheme.NoActionBar" >
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

### Retrieving info from the TMDB:
The main contract for accessing the TMDB using Retrofit is established in [`DAO.TMDbApiEndpointInterface`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE1/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/DAO/TMDbApiEndpointInterface.java). Here's an example of a method definition for querying a Movie:

```java
/**
 * Search for movies by title.
 * Example: http://api.themoviedb.org/3/search/movie?api_key=b0cacca60a21f3cad6192dc3d942f18a&query=%22007%22
 * @return Search result
 */
@GET("search/movie")
Call<TMDBDTO> getMovieSearch(@Query("api_key") String key, @Query("query") String query, @Query("language") String lang);
```

A Retrofit instance is built and used in the [`MovieLab`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE1/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/model/MovieLab.java) class. Here's an example using the method defined in the service contract ([`DAO.TMDbApiEndpointInterface`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE1/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/DAO/TMDbApiEndpointInterface.java)) for querying movies that are now playing in theaters:

```java
  // Retrofit instance:
  final Retrofit retrofit = new Retrofit.Builder()
          .baseUrl(TMDbApiEndpointInterface.NOW_PLAYING_URL)
          .addConverterFactory(GsonConverterFactory.create())
          .build();
  ...
  // Contract:
  final TMDbApiEndpointInterface service = retrofit.create(TMDbApiEndpointInterface.class);
  ...
  // List of movies and Call to the service:
  List<Movie> aux = new ArrayList<>();
  Call<TMDBDTO> callSync = null;
  ...
  // Call is sync but is executed in a different thread from the UI thread:
  callSync = service.getMoviesNowPlaying(TMDbApiEndpointInterface.APY_KEY, lang);
  ...
  // Add movies to a list which is returned to the caller:
  aux.addAll(callSync.execute().body().getResults());
```

### Populating the list
These results are consumed by the [`MovieListFragment`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE1/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/controller/MovieListFragment.java), using an inner class (MovieAdapter extends ArrayAdapter<Movie>):

```Java
private class MovieAdapter extends ArrayAdapter<Movie>{

    public MovieAdapter(List<Movie> movies){
        super(getActivity(), 0, movies);
    }


    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        // If we weren't given a view, inflate one
        if (convertView == null){
            convertView = getActivity().getLayoutInflater()
                    .inflate(R.layout.list_item, null);
        }

        // Configure the view for this Crime
        Movie movie = getItem(position);

        CircleImageView movieAvatar = (CircleImageView)convertView.findViewById(R.id.avatar);
        TextView movieTitle = (TextView)convertView.findViewById(R.id.movie_list_item_title);


        Picasso.with(getActivity()).load(TMDbApiEndpointInterface.IMAGE_BASE_URL+movie.getBackdropPath())
                .placeholder(R.drawable.now_playing).into(movieAvatar);
        movieTitle.setText(movie.getTitle());

        return convertView;
    }
}
```

### Displaying the Movie Detail:
The interface for handling selection events is defined in [`MovieListFragment`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE1/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/controller/MovieListFragment.java):

```java
public interface MovieItemSelectionListener {
    void movieSelected(Movie movie);
}
```

The proper behaviour is implemented by the [`MainActivity`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE1/TMDBISEL/app/src/main/java/pt/isel/pdm/li51n/g4/tmdbisel/MainActivity.java):

```java
@Override
public void movieSelected(Movie movie) {
    isDetail = true;
    if(Commons.isSinglePane(this)){
        if(mFragmentContainer != null){
            mFragmentContainer = MovieFragment.newInstance(movie);
            mFragmentManager.beginTransaction()
                    .replace(R.id.fragmentContainer, mFragmentContainer, TMDbISELApplication.TAG_MOVIE_DETAIL_FRAGMENT)
                    .setTransition(FragmentTransaction.TRANSIT_FRAGMENT_OPEN)
                    .addToBackStack(TMDbISELApplication.TAG_MOVIE_DETAIL_FRAGMENT)
                    .commit();
        }
    } else {    // DUAL PANE
        mDetailFragment = mFragmentManager.findFragmentByTag(TMDbISELApplication.TAG_MOVIE_DETAIL_FRAGMENT);
        if(mDetailFragment == null){
            mDetailFragment = MovieFragment.newInstance(movie);
            mFragmentManager.beginTransaction()
                    .add(R.id.fragmentDetailContainer, mDetailFragment, TMDbISELApplication.TAG_MOVIE_DETAIL_FRAGMENT)
                    .setTransition(FragmentTransaction.TRANSIT_FRAGMENT_OPEN)
                    .commit();
        } else {
            ((MovieFragment) mDetailFragment).updateMovie(movie);
        }
        findViewById(R.id.fragmentDetailContainer).setVisibility(View.VISIBLE);
    }
}
```

## 6. Sanity Tests
Tests designed to assert the functionality of the Retrofit / Gson stack, both synchronously and asynchronously are implemented in the [`SanityTest`](https://github.com/isel-leic-pdm/1516-1-LI51N-G04/blob/master/SE1/TMDBISEL/app/src/androidTest/java/pt/isel/pdm/li51n/g4/tmdbisel/SanityTest.java) TestCase.

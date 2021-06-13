```java
@RunWith(MockitoJUnitRunner.class)
public class MovieListViewModelTest {

    @Rule
    public TestRule rule = new InstantTaskExecutorRule();

    @Mock
    private MovieRepositoryImpl repo;

    private MovieListViewModel vm;

    private MovieResponse movieRes;
    private List<Movie> movieList;

    @Before
    public void setUp() {
        RxAndroidPlugins.setInitMainThreadSchedulerHandler(
                __->Schedulers.trampoline());
        vm = new MovieListViewModel(repo);
        movieRes = new MovieResponse();
        movieList = new ArrayList<>();
        movieRes.setResult(movieList);
        mocking();
    }

    private void mocking() {
        Mockito.when(repo.getMovieList()).thenReturn(Single.just(movieRes));
    }

    @Test
    public void testIfLiveDataHasValue() throws InterruptedException {
        vm.getMovieList();
        TestUtil.getOrAwaitValue(vm.movieList);
        assertThat(vm.movieList.getValue(), is(movieRes.getResult()));
    }

    @Test
    public void testIfRepoGetMovieListIsCalled() {
        vm.getMovieList();
        Mockito.verify(repo).getMovieList();
    }

    @Test
    public void testIfRepoInsertMovieListToRoomIsCalled() throws InterruptedException {
        Mockito.when(repo.insertMovieListToRoom(movieList))
                .thenReturn(Completable.complete());
        vm.getMovieList();
        TestUtil.getOrAwaitValue(vm.movieList);
        Mockito.verify(repo).insertMovieListToRoom(movieList);
    }

    @Test
    public void testRepoGetMovieList() {
        repo.getMovieList()
                .test()
                .assertValue(movieRes)
                .assertComplete()
                .assertNoErrors();
    }
}
```
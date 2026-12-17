<script lang="ts">
  import ExternalLink from '@lucide/svelte/icons/external-link';
  import FolderList from '$lib/components/frontpage/FolderList.svelte';
  import NavBar from '$lib/components/frontpage/NavBar.svelte';
  import Credits from '$lib/components/frontpage/Credits.svelte';
  import type { PageProps } from './$types';
  import FrontpageList from '$lib/components/frontpage/FrontpageList.svelte';

  const modules = import.meta.glob('/src/routes/applet/calculus/**/+page.svelte');

  const fileUrls = Object.keys(modules).map((rawUrl) =>
    // Remove head of path and extension
    rawUrl.replace('/src/routes/applet/calculus/', '').replace('/+page.svelte', '')
  );

  let { data }: PageProps = $props();

  // set custom titles for applets and applet folders
  const titles: Record<string, string> = {
    'calculus/limits_at_infinity/one_over_one_plus_e_to_the_minus_x': '$\\frac{1}{1+e^{-x}}$',
    'calculus/limits_at_infinity/sine_of_x_over_x_squared': '$\\sin{\\frac{x}{x^2}}$',
    'calculus/special_types_of_series/lower_bound_for_p-series': 'Lower bound for $p$-series',
    'calculus/special_types_of_series/upper_bound_for_p-series': 'Upper bound for $p$-series',
    'calculus/power_series/power_series_of_f1': 'Power series of $\\dfrac{1}{1-x}$',
    'calculus/power_series/power_series_of_f2': 'Power series of $\\dfrac{1}{5+x}$',
    'calculus/power_series/Bessel_functions_0_and_1': 'Bessel functions $J_0$ and $J_1$',
    'calculus/properties_of_sequences/sequence_an_with_f':
      'A sequence $(a_n)_{n=1}^{\\infty}$ with $a_n=\\dfrac{n}{n+1}$ and the function $f(x)=\\dfrac{x}{x+1}$',
    'calculus/properties_of_sequences/sequence_bn_with_g':
      'A sequence $(b_n)_{n=1}^{\\infty}$ with $b_n=\\dfrac{2n}{n^2+1}$ and the function $g(x)=\\dfrac{2x}{x^2+1}$',
    'calculus/properties_of_sequences/sequence_an_with_f_and_bounds':
      'A sequence $(a_n)_{n=1}^{\\infty}$ with $a_n=\\dfrac{n}{n+1}$, the function $f(x)=\\dfrac{x}{x+1}$ and upper and lower bounds',
    'calculus/properties_of_sequences/sequence_bn_with_g_and_bounds':
      'A sequence $(b_n)_{n=1}^{\\infty}$ with $b_n=\\dfrac{2n}{n^2+1}$ and the function $g(x)=\\dfrac{2x}{x^2+1}$ and upper and lower bounds'
  };

  const folderTitles: Record<string, string> = {
    'curves_in_R^2': 'Curves in $\\mathbb{R}^2$',
    slopes_of_curves_in_R2: 'Slopes of curves in $\\mathbb{R}^2$'
  };
</script>

<NavBar
  bookTitle="Open Calculus book"
  bookURL="https://tudelft-prime-books.github.io/Calculus/"
  {fileUrls}
  directory="calculus/"
/>

<div class="mx-auto my-32 max-w-4xl rounded-xl bg-blue-50 p-10">
  <div class="prose w-full max-w-full">
    <h1>Interactive Calculus applets</h1>
    These applets were created for the
    <a
      class="inline-flex items-center gap-1 hover:underline"
      href="https://tudelft-prime-books.github.io/Calculus/"
    >
      TU Delft Open Calculus book <ExternalLink class="h-4 w-4" /></a
    >. Abstract calculus concepts are visualized in an interactive way to help students understand
    the material better. Using 2D and 3D graphics, the applets provide a hands-on experience to
    explore the concepts.

    <p>
      The applets are sorted by the paragraph that they are associated with in the book. Feel free
      to explore each applet by clicking on the links below.
    </p>

    <FrontpageList />

    <blockquote class="border-green-400/50 bg-green-400/10 py-2 text-green-800">
      <span class="font-bold">Hint:</span>
      Press
      <kbd
        class="bg-muted text-muted-foreground pointer-events-none inline-flex h-5 items-center gap-1 rounded border px-1.5 font-mono text-[10px] font-medium opacity-100 select-none"
      >
        <span class="text-xs">⌘/Ctrl</span>K
      </kbd> to search through all applets.
    </blockquote>
  </div>

  <FolderList
    {fileUrls}
    {titles}
    {folderTitles}
    directory="calculus/"
    appletUsageInBook={data['Calculus']}
  />

  <Credits
    bookURL="https://tudelft-prime-books.github.io/Calculus/"
    bookName="TU Delft Open Calculus book"
  />

  <div class="rounded bg-slate-300 p-10">
    <img class="h-20 w-full object-contain" alt="prime-tudelft" src="/logo-black.png" />
  </div>
</div>

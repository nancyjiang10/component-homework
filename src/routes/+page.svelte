<!--
@component
This is your page!
-->
<script>
  // Import all the news furniture components
  import ArticleHeader from '$lib/components/ArticleHeader.svelte';
  import ArticleBody from '$lib/components/ArticleBody.svelte';
  import Image from '$lib/components/Image.svelte';
  import RelatedLinks from '$lib/components/RelatedLinks.svelte';
  import Blockquote from '$lib/components/Blockquote.svelte';
  import BigNumber from '$lib/components/BigNumber.svelte';
  import Dashboard from '$lib/components/Dashboard.svelte';
  import PromoBox from '$lib/components/PromoBox.svelte';
  import AuthorBio from '$lib/components/AuthorBio.svelte';
  import BreakingAlert from '$lib/components/BreakingAlert.svelte';
  import StoryCard from '$lib/components/StoryCard.svelte';

  // Article metadata
  let headline = 'Become a force for good. Join our next class.';
  let byline = 'NYCity News Service';
  let pubDate = '2026-01-31';

  // Related stories
  const relatedStories = [
    { headline: 'How America\'s top news organizations escape rigid publishing systems to design beautiful data-driven stories on deadline.', href: 'https://palewi.re/docs/coding-the-news/' },
    { headline: 'How to install, configure and use Visual Studio Code, GitHub and Copilot', href: 'https://palewi.re/docs/coding-the-news/scripts/week-1/' },
    { headline: "How to publish a website with Node.JS and GitHub Actions", href:"https://palewi.re/docs/coding-the-news/scripts/week-2/"},
  ];
</script>

<!-- This sets the page title in the browser tab -->
<svelte:head>
  <title>{headline} | NYCity News Service</title>
  <meta name="description" content="At the Craig Newmark Graduate School of Journalism at the City University of New York, change is in our DNA. That comes of being born in 2006, as the digital revolution was transforming our profession in ways none of us could have imagined." />
</svelte:head>

<!-- Breaking News Alert -->
<BreakingAlert
  headline="Students launch new independent newsroom at CUNY focused on underreported communities"
  url="https://apnews.com/"
/>

<!-- Your page content goes here -->
<div class="container">
  
  <!-- Article Header: Headline, byline, and publication date -->
  <ArticleHeader
    {headline}
    {byline}
    {pubDate}
  />

  <!-- Lead Image: Animated gif of students at the journalism school -->
  <Image
    src="/example-photo.gif"
    alt="The Craig Newmark Graduate School of Journalism is at 219 West 40th Street in Midtown Manhattan."
    caption="The Craig Newmark Graduate School of Journalism is at 219 West 40th Street in Midtown Manhattan."
    credit="Craig Newmark Graduate School of Journalism"
  />

<Dashboard>
  <BigNumber
    number="2006"
    label="Year Founded"
  />

  <BigNumber
    number="1,300"
    label="Alumni"
  />

  <BigNumber
    number="50%"
    label="Attend tuition free"
    footnote="As of Aug. 2025"
  />
</Dashboard>

  <!-- Article Body: The main story text with proper typography -->
  <ArticleBody>
    <p>
      At the Craig Newmark Graduate School of Journalism at the City University of New York, change is in our DNA. That comes of being born in 2006, as the digital revolution was transforming our profession in ways none of us could have imagined.
    </p>

    <p>
      We fashioned a school to teach the latest storytelling, entrepreneurial, and technological skills alongside reporting, writing, and ethics. Beyond that, we’ve crafted a culture that spurns complacency, that isn’t afraid to pivot before the ground under us shifts.
    </p>

    <p>
      Our mission is to serve the public interest – by training new journalists from varied economic, racial, and cultural backgrounds who will bring much-needed diversity to newsrooms, by helping mid-career journalists retool their skills, and by partnering with other media organizations to find new paths to excellence.
    </p>

    <p>
      Our low tuition rates, along with the added backing of private donors, allow candidates for our master’s degrees in journalism and engagement journalism to receive a world-class education at an affordable price. We also offer a unique bilingual master’s in journalism for students fluent in English and Spanish.
    </p>
    <PromoBox
      title="Join Our Next Class"
      text="The Craig Newmark Graduate School of Journalism is now accepting applications for the next cohort of students. Apply today to become part of a community dedicated to excellence in journalism and public service."
      buttonText="Apply Now"
      buttonUrl="https://www.journalism.cuny.edu/future-students/admissions/how-to-apply/"
    />
    <p>
      Our three media centers provide research, training, thought leadership, industry meet-ups, and financial support for quality journalistic work.
    </p>

<Blockquote
  quote="As I know back over a misspent life I find myself more nand more convinced that I had more fun doing news reporting than in any other enterprise. It really is the life of kings."
  attribution="-H.L.Mencken"
/>
    <p>
      We also offer a robust professional education program through regular evening and weekend workshops. And we support in-depth reporting projects of professional journalists through fellowship grants.
    </p>

<Blockquote
  quote="The value of CUNY is incredible. I didn't go here but Watergate probably would've gotten broken sooner if I had."
  attribution="Bob Woodward"
/>
    <p>
      Classes are led by accomplished full-time faculty and adjuncts, who tap their networks to help students and graduates find internships, freelance opportunities and — the ultimate prize — jobs.
    </p>

    <p>
      At a time when our profession is reeling from financial pressures and lack of trust, the Newmark Graduate School of Journalism is committed to producing the next generation of skilled, ethically minded, and diverse journalists.
    </p>

    <p>
      We invite you to be part of our world.
    </p>
  </ArticleBody>

  <!-- Author Bio -->
  <AuthorBio
    photo="/nancy-jiang.jpg"
    name="Nancy Jiang"
    title="Graphics Reporter"
    socialUrl="https://nancyjiang.com/"
  />

  <!-- Featured Story Card -->
  <StoryCard
    thumbnail="https://cdn.nycitynewsservice.com/blogs.dir/9/files/2025/11/Screen-Shot-2025-11-25-at-3.40.42-PM-768x506.png"
    headline="Mayor Adams Pushes 'After-School for All' Plan, but Providers Cite Budget Shortfalls"
    url="https://www.nycitynewsservice.com/2025/11/25/mayor-adams-pushes-after-school-for-all-plan-but-providers-cite-budget-shortfalls/"
  />

  <!-- Related Stories: Links to other articles -->
  <RelatedLinks
    title="Related Stories"
    links={relatedStories}
  />

</div>

<style>
  /* Styles here only apply to this page */
  .container {
    padding: var(--spacing-lg) var(--spacing-md);
  }
</style>
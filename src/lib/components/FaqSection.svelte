<script>
    import { FaqItem, Button } from "$components";
    import twitterIcon from "$assets/icons/twitter.webp";

    const faqs = [
  {
    question: "What will I learn from this ebook?",
    answer: "This ebook provides a comprehensive guide to relocating to Spain, covering everything from securing the right visa and navigating legal processes to finding housing, opening a bank account, and adjusting to the local culture."
  },
  {
    question: "Who is this ebook for?",
    answer: "This ebook is perfect for anyone considering a move to Spain, whether you're planning a short-term stay or a permanent relocation. It’s ideal for digital nomads, retirees, students, and remote workers."
  },
  {
    question: "How much does the ebook cost?",
    answer: "The ebook is priced at $10. This one-time purchase grants you immediate access to all the content, including detailed chapters, actionable checklists, and bonus resources."
  },
  {
    question: "Is the information in the ebook up-to-date?",
    answer: "Yes, the ebook is regularly updated to reflect the latest changes in Spanish immigration laws, visa requirements, and other relevant information."
  },
  {
    question: "Can I get a refund if I'm not satisfied?",
    answer: "Absolutely. We offer a 30-day money-back guarantee. If you feel that the ebook did not meet your expectations or didn’t provide the value you were looking for, we’ll issue a full refund."
  }
];

let questionCurrentlyExpanded = $state(-1);
 
 function onclick(index){

  if(questionCurrentlyExpanded === index){
    questionCurrentlyExpanded = -1;
  } else{
 questionCurrentlyExpanded = index;
  }
 
 }
</script>

<section class="landing-page-section">
    <h2 class="mb-l">Frequently asked questions</h2>

    <div class="faq-container">
        {#each faqs as faq, index}
         <FaqItem {faq} isExpanded={index === questionCurrentlyExpanded} onclick={()=> onclick(index)} />  
        {/each} 
    </div>

    <div class="additional-info container">
        <Button class="mt-s">Buy Now</Button>
        <br>
        <p>Any other questions?</p>
        <br>
        <p class ="p-1">
            Hit me up on 
            <a href="https://www.twitter.com" target="_blank" rel="noopener noreferrer">
                Twitter <img src={twitterIcon} class="twitter-icon" alt="Twitter icon" />
            </a>
        </p>
    </div>
</section>
<style>
 .additional-info{
    display:flex;
    flex-direction:column;
    align-items: center;
    color:grey;
 }
 .twitter-icon{

    width: 16px;
    height: 16px;
 }
 .p-1{
 text-decoration: underline;
 }
</style>
```
//https://medium.com/@kbalaji.kks/playwright-handling-alert-prompt-new-window-new-tab-91b8377c9b03
test('new window handling-when second window resource url is not known', async({page}) => {
//   await page.goto('https://automatenow.io/sandbox-automation-testing-practice-website/window-operations/')
  
//   const [pageTwo] = await Promise.all([
// //listener
//     page.waitForEvent('popup'),  

// //event on the promise page. When click the button, new/second window is launched
// //second window url is not known                                 
//     await page.locator('button[onclick="newWindow()"] b').click()    
//   ])
//   expect(pageTwo.url()).toContain('google')
//   await pageTwo.locator('input[title="Search"]').type('playwright.dev')
//   await pageTwo.getByText('Google Search').click({timeout:25000}) 

await page.goto('http://localhost:3000/');






# auth:
#   # see https://backstage.io/docs/auth/ to learn about auth providers
#   providers:
#     # See https://backstage.io/docs/auth/guest/provider
#     guest: {}


  const [pageTwo] = await Promise.all([
//listener
    page.waitForEvent('popup'),  

//event on the promise page. When click the button, new/second window is launched
//second window url is not known                                 
await page.getByRole('button', { name: 'Sign In' }).click()  
  ])

  expect(pageTwo.url()).toContain('microsoftonline')
  await pageTwo.getByPlaceholder('Email, phone, or Skype').fill("hello world!!!!");
  await pageTwo.getByRole('button', { name: 'Next' }).click({timeout:25000}) 
});

```
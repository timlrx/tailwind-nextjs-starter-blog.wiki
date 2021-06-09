<details>
<summary>Default build / Codesandbox fails with a `TypeError: xxx is not a function`</summary>
Please check on your node version and ensure that it is >=12. 
Codesandbox uses node 10 by default while tailwindcss requires node >=12. 
</details>

<details>
<summary>Can you add localization / i18n support?</summary>
Next.js has [built-in support for i18n](https://nextjs.org/docs/advanced-features/i18n-routing) so you can modify the next.config.js file to support it. 
</details>

<details>
<summary>Can you add a featured image to the blog post?</summary>
Nope, sorry - I prefer to have greater control over the images rendered in the post.
`images` in the front-matter are used for SEO purposes. 

Luckily, you can very easily customize `PostLayout` to render the image with the frontmatter information already passed to the template
</details>

<details>
<summary>How can I use redux in the template?</summary>
See this [demo branch](https://github.com/timlrx/tailwind-nextjs-starter-blog/pull/62) for more information. For more information refer to nexjs documentation. 
</details>

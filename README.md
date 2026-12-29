<div align="center">

<!-- Fixed Header Banner (No unencoded '&' error) -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:0A66C2,100:00C6FF&height=190&section=header&text=Ali%20Akram&fontSize=58&fontColor=FFFFFF&fontAlignY=36&desc=Senior%20.NET%20and%20AI%20Team%20Lead%20%7C%20SaaS%20Founder&descAlignY=60&descSize=20" width="100%" alt="Ali Akram Header" />

<!-- Animated Typing Subtitle -->
<a href="https://www.aliakramtushar.com/"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=38BDF8&center=true&vCenter=true&width=680&lines=ASP.NET+Core+(.NET+8%2F10)+%2B+Angular+Architect;Building+Multi-Tenant+SaaS+%26+Textile+ERP+Systems;Integrating+AI+Chatbots+%26+Fintech+Payment+Gateways;Founder+of+DInventory+%7C+5+Live+SaaS+Products" alt="Typing SVG" /></a>

<br>

<!-- Action Badges (Single line removes tiny underline dots) -->
<p align="center"><a href="https://www.aliakramtushar.com/"><img src="https://img.shields.io/badge/Portfolio-aliakramtushar.com-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;<a href="https://www.linkedin.com/in/aliakramtushar/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;<a href="mailto:aliakramtushar@gmail.com"><img src="https://img.shields.io/badge/Email-aliakramtushar%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a></p>

<!-- Quick Stats Strip (High-contrast icons for Dark Mode) -->
<p align="center"><img src="https://img.shields.io/badge/Experience-8%2B%20Years-0F172A?style=flat-square&logo=clockify&logoColor=38BDF8" alt="8+ Years" />&nbsp;<img src="https://img.shields.io/badge/Stack-.NET%208%2F10%20%2B%20Angular%20%2B%20AI-0F172A?style=flat-square&logo=dotnet&logoColor=A78BFA" alt="Core Stack" />&nbsp;<img src="https://img.shields.io/badge/SaaS%20Suite-5%20Live%20Products-0F172A?style=flat-square&logo=rocket&logoColor=34D399" alt="5 Live Products" />&nbsp;<img src="https://img.shields.io/badge/Location-Dhaka%2C%20Bangladesh-0F172A?style=flat-square&logo=googlemaps&logoColor=FB7185" alt="Dhaka" /></p>

</div>

---

### 👨‍💻 `Developer.cs`

```csharp
public sealed record SeniorDotNetEngineer(
    string Name = "Ali Akram",
    string Role = "Senior .NET & AI Team Lead",
    string Stack = "ASP.NET Core (.NET 8/10) + Angular + AI",
    string[] Domains = ["Textile ERP", "Fintech", "Multi-Tenant SaaS"],
    int YearsExperience = 8
)
{
    public Task ArchitectAsync(Requirements req)
        => CleanArchitecture.DeliverAsync(req, aiAssisted: true);
}

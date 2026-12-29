<div align="center">

<!-- Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A66C2,100:00C6FF&height=180&section=header&text=Ali%20Akram&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=Senior%20.NET%20%26%20AI%20Team%20Lead%20%7C%20Clean%20Architecture%20%7C%20SaaS%20Founder&descAlignY=62&descSize=18" width="100%" alt="Ali Akram Header" />

<!-- Action Badges -->
<p align="center">
  <a href="https://www.aliakramtushar.com/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-aliakramtushar.com-0A66C2?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/aliakramtushar/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:aliakramtushar@gmail.com">
    <img src="https://img.shields.io/badge/Email-aliakramtushar%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<!-- Quick Stats Strip -->
<p align="center">
  <img src="https://img.shields.io/badge/Experience-8%2B%20Years-1E293B?style=flat-square&logo=clockify&logoColor=00C6FF" alt="8+ Years" />
  <img src="https://img.shields.io/badge/Core%20Stack-.NET%208%2F10%20%2B%20Angular%20%2B%20AI-1E293B?style=flat-square&logo=dotnet&logoColor=512BD4" alt="Core Stack" />
  <img src="https://img.shields.io/badge/SaaS%20Suite-5%20Live%20Products-1E293B?style=flat-square&logo=rocket&logoColor=10B981" alt="5 Live Products" />
  <img src="https://img.shields.io/badge/Location-Dhaka%2C%20Bangladesh-1E293B?style=flat-square&logo=googlemaps&logoColor=F43F5E" alt="Dhaka" />
</p>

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

# Initialize the plot
fig, ax = plt.subplots(figsize=(15, 10))
ax.set_xlim(0, 15)
ax.set_ylim(0, 10)

# VPC Rectangle
vpc = Rectangle((1, 2), 13, 6, edgecolor='black', facecolor='none', linewidth=2, label="VPC")
ax.add_patch(vpc)
plt.text(7.5, 7.8, "VPC", horizontalalignment='center', verticalalignment='center', fontsize=12, fontweight='bold')

# Public Subnet
public_subnet = Rectangle((1.5, 2.1), 5.5, 5.8, edgecolor='blue', facecolor='none', linewidth=1.5, label="Public Subnet")
ax.add_patch(public_subnet)
plt.text(4.25, 7.5, "Public Subnet", horizontalalignment='center', verticalalignment='center', fontsize=10, fontweight='bold')

# Private Subnet
private_subnet = Rectangle((8, 2.1), 5.5, 5.8, edgecolor='green', facecolor='none', linewidth=1.5, label="Private Subnet")
ax.add_patch(private_subnet)
plt.text(10.75, 7.5, "Private Subnet", horizontalalignment='center', verticalalignment='center', fontsize=10, fontweight='bold')

# Internet Gateway
internet_gateway_box = Rectangle((3, 6.5), 2.5, 0.8, edgecolor='black', facecolor='lightgrey')
ax.add_patch(internet_gateway_box)
plt.text(4.25, 6.9, "Internet Gateway", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

# Elastic Load Balancer
elb_box = Rectangle((3, 5.5), 2.5, 0.8, edgecolor='black', facecolor='lightgrey')
ax.add_patch(elb_box)
plt.text(4.25, 5.9, "Elastic Load Balancer\n(ELB)", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

# Web Servers
web_server_1_box = Rectangle((1.75, 4.5), 2, 0.8, edgecolor='black', facecolor='lightgrey')
ax.add_patch(web_server_1_box)
plt.text(2.75, 4.9, "Web Server 1\n(Linux)", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

web_server_2_box = Rectangle((4.75, 4.5), 2, 0.8, edgecolor='black', facecolor='lightgrey')
ax.add_patch(web_server_2_box)
plt.text(5.75, 4.9, "Web Server 2\n(Linux)", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

# AWS WAF and AWS Shield
waf_box = Rectangle((3, 3.5), 2.5, 0.8, edgecolor='black', facecolor='lightgrey')
ax.add_patch(waf_box)
plt.text(4.25, 3.9, "AWS WAF", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

shield_box = Rectangle((3, 2.5), 2.5, 0.8, edgecolor='black', facecolor='lightgrey')
ax.add_patch(shield_box)
plt.text(4.25, 2.9, "AWS Shield", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

# NAT Gateway
nat_gateway_box = Rectangle((10, 6.5), 2, 0.8, edgecolor='black', facecolor='lightgrey')
ax.add_patch(nat_gateway_box)
plt.text(11, 6.9, "NAT Gateway", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

# Application Server
app_server_box = Rectangle((9, 4.5), 3, 0.8, edgecolor='black', facecolor='lightgrey')
ax.add_patch(app_server_box)
plt.text(10.5, 4.9, "Application Server\n(Waiver & Membership System)", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

# RDS
rds_box = Rectangle((10, 2.5), 2, 0.8, edgecolor='black', facecolor='lightgrey')
ax.add_patch(rds_box)
plt.text(11, 2.9, "RDS (Database)", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

# S3 Storage Buckets
plt.text(2, 8.5, "Static Content Storage\n(S3 Bucket)", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))
plt.text(13, 8.5, "Backup Storage\n(S3 Bucket)", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

# IAM
plt.text(2, 1, "IAM (Permissions and Access)", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

# CloudFront
plt.text(13, 1, "CloudFront (CDN)", horizontalalignment='center', verticalalignment='center', fontsize=10, bbox=dict(facecolor='none', edgecolor='none'))

# Connections
arrow_params = dict(length_includes_head=True, head_width=0.2, head_length=0.2, width=0.02, color='black')
# Arrows behind the boxes
ax.add_patch(FancyArrow(4.25, 6.5, 0, -0.6, zorder=0, **arrow_params))  # Internet Gateway to ELB
ax.add_patch(FancyArrow(4.25, 5.5, -1.5, -0.6, zorder=0, **arrow_params))  # ELB to Web Server 1
ax.add_patch(FancyArrow(4.25, 5.5, 1.5, -0.6, zorder=0, **arrow_params))  # ELB to Web Server 2
ax.add_patch(FancyArrow(2.75, 4.5, 7.75, -1.2, zorder=0, **arrow_params))  # Web Server 1 to Application Server
ax.add_patch(FancyArrow(5.75, 4.5, 5.25, -1.2, zorder=0, **arrow_params))  # Web Server 2 to Application Server
ax.add_patch(FancyArrow(11, 4.5, 0, -1.6, zorder=0, **arrow_params))  # Application Server to RDS
ax.add_patch(FancyArrow(2, 8.2, 1.25, -0.7, zorder=0, **arrow_params))  # Static Content Storage to Public Subnet
ax.add_patch(FancyArrow(13, 8.2, -1.25, -0.7, zorder=0, **arrow_params))  # Backup Storage to Private Subnet

# Set plot settings
ax.set_xticks([])
ax.set_yticks([])
ax.set_aspect('equal')
plt.title("Climbing Gym Cloud Environment Diagram")
plt.legend(loc='upper left')

# Display the plot
plt.show()
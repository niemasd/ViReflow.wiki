ViReflow simply produces [Reflow](https://github.com/grailbio/reflow) run files, but to actually *execute* those run files. Here, we provide some guidance regarding installing Reflow. These instructions assume you are using a Linux environment, and if you are using Windows, we highly recommend using the [Windows Subsystem for Linux (WSL)](https://ubuntu.com/wsl).

## Step 1: Install Reflow Binary
Binaries for each Reflow release version can be found on the [Releases](https://github.com/grailbio/reflow/releases) section of the Reflow GitHub repository. Simply download the newest Reflow binary, make executable, and move to somewhere in your `PATH`, e.g. the following:

```bash
wget https://github.com/grailbio/reflow/releases/download/reflow1.6.0/reflow1.6.0.linux.amd64
sudo mv reflow1.6.0.linux.amd64 /usr/local/bin/reflow
sudo chmod a+x /usr/local/bin/reflow
```

We have only tested ViReflow on Reflow v1.6.0, so we personally recommend using that version.

## Step 2: Set AWS Credentials in Environment
Reflow requires access to your AWS credentials from within your environment via the following environment variables:
* `AWS_ACCESS_KEY_ID`
* `AWS_SECRET_ACCESS_KEY`
* `AWS_REGION`

You can create/view these values from the AWS Console (instructions adapted from [here](https://stackoverflow.com/a/37947853)):
1. Open the **AWS Console**: https://console.aws.amazon.com/
2. Click on your username near the top right and select **My Security Credentials**
3. Click on **Users** in the sidebar
4. Click on your username
5. Click on the **Security Credentials** tab
6. Click **Create Access Key**
7. Click **Show User Security Credentials**

Note that the above instructions might not apply to every AWS account: there may be multiple ways to find/configure the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` depending on how your account is set up. The following AWS documentation may be helpful:

https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html

Once you have found the appropriate values for your account's AWS credentials, set those environment variables in your Linux environment, e.g. by adding the following to your `.bashrc` (replace `...` with your values):

```bash
export AWS_REGION=...
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
```

## Step 3: Run Reflow Configuration
Once the environment variables are set (you may need to restart your Linux environment for your `.bashrc` to reload), you can set up Reflow's EC2 cluster manager as follows:

```bash
mkdir -p ~/.reflow
reflow setup-ec2
```

This will create two files in the `~/.reflow` directory: `config.yaml` and `reflow.pem`.

## Step 4: Set Up Reflow S3-based Cache
Reflow also does some fancy stuff regarding caching (see the [Reflow GitHub repository](https://github.com/grailbio/reflow) for more information). To set that up, you need to do the following (replace `YOURNAME` with whatever name you want to use):

```bash
reflow setup-s3-repository YOURNAME-quickstart-cache
reflow setup-dynamodb-assoc YOURNAME-quickstart
```

## Optional Tips
After completing Steps 1-4 above, you should be able to use Reflow. However, depending on your AWS resources, some of the following tips may be helpful.

### Disallow Using Specific Instance Types
AWS places vCPU quotas on accounts by default, and one marketing hurdle is that it may be easier to increase your vCPU quota for certain instance types than for others. For example, you may want to only allow Reflow to spin up "standard" AWS EC2 instance types (A, C, D, H, I, M, R, T, and Z). To change which instance types Reflow can spin up, you can edit the `~/.reflow/config.yaml` file. Specifically, under the `ec2cluster:` key, under the `instancetypes:` subkey, you should see a long list of instance types:

```yaml
...
ec2cluster:
  ...
  instancetypes:
  - c5d.xlarge
  - m5dn.xlarge
  ...
```

To disallow Reflow from spinning up specific instance types, simply delete the corresponding lines in this `instancetypes:` list. For example, I can delete `c5d.xlarge` if I don't want Reflow to spin up any instances of that type:

```yaml
...
ec2cluster:
  ...
  instancetypes:
  - m5dn.xlarge
  ...
```

Alternatively, if you fear you'll forget how to revert to the original list if you ever need to in the future, you can simply comment-out those specific instance types using the `#` symbol:

```yaml
...
ec2cluster:
  ...
  instancetypes:
  #- c5d.xlarge
  - m5dn.xlarge
  ...
```

### Enabling Spot Instances
By default, Reflow doesn't utilize [Spot Instances](https://aws.amazon.com/ec2/spot), which can be *much* cheaper than [On-Demand Instances](https://aws.amazon.com/ec2/pricing/on-demand/). To learn more about the trade-offs between Spot vs. On-Demand, refer to the AWS EC2 documentation, and/or contact their marketing team. If you decide you want to enable Reflow to utilize Spot instances, you can simply modify the `~/.reflow/config.yaml` file by adding a new `spot: true` entry under the `ec2cluster:` key, as follows:

```yaml
...
ec2cluster:
  spot: true # added this to enable Spot Instances
  ...
  instancetypes:
  - c5d.xlarge
  - m5dn.xlarge
  ...
```

### Increasing Max Instances
By default, Reflow will only spin up a maximum of 10 instances. To change this, you can simply modify the `~/.reflow/config.yaml` file by changing the value of the `maxinstances:` and `maxpendinginstances:` keys, as follows:

```yaml
...
ec2cluster:
  ...
  maxinstances: 9999
  maxpendinginstances: 9999
  ...
```

### Editing the AWS Region AMI
For some reason, on some environments I installed Reflow, I had to manually update the AWS Region AMI. To find your region's AMI, you can check the following file:

https://stable.release.flatcar-linux.net/amd64-usr/2512.2.1/flatcar_production_ami_all.txt

For example, for `us-east-2`, the AMI would be `ami-083c654d2f0469f9e`. Then, you can simply modify the `~/.reflow/config.yaml` file by changing the value of the `ami:` key, as follows:

```yaml
...
ec2cluster:
  ...
  ami: ami-083c654d2f0469f9e
  ...
```

### Requesting AWS Service Quota Increases
If you are trying to use ViReflow to analyze massive numbers of samples, Reflow may run into issues spinning up sufficient AWS computational resources to handle your analysis completely in parallel. Specifically, when you execute `reflow run my_samples.rf` where `my_samples.rf` has a very large number of samples (e.g. thousands+), Reflow may report an error message similar to the following:

```
reflow: ec2cluster: error while launching EC2 instance: SomeErrorType: You have exceeded ____...
```

Fortunately, these limitations are purely related to AWS marketing and are not inherent computational issues, and as such, they can be remedied by communicating with AWS support. Specifically, AWS accounts have "AWS service quotas" (previously referred to as "limits"), which begin with some default values that you can request to be increased. You can find more information about such requests here:

https://docs.aws.amazon.com/general/latest/gr/aws_service_limits.html

We have encountered the following two limits when attempting to benchmark ultra-large datasets (e.g. 1K or 10K samples):

* **`VcpuLimitExceeded`:** We needed to request an increase in our vCPU limit. See [this page](https://aws.amazon.com/premiumsupport/knowledge-center/ec2-on-demand-instance-vcpu-increase/) and [this page](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) for more information
* **`VolumeLimitExceeded`:** We needed to request an increase in our volume storage limit. See [this page](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) for more information